# AI 维护指南 — W1700K 定制 OpenWrt 固件

> **本文件夹面向 AI 助手与新维护者。** 目标：不依赖任何对话历史，仅凭本文档即可理解工程全貌并安全地执行修改。
> 建议阅读顺序：§1 定位 → §2 结构 → §3 构建 → §6 踩坑历史 → §7 修改速查。
> 维护纪律：**每次做出影响构建/运行的修改后，把新坑追加到 §6，把新决策追加到 §5。**

## 1. 工程定位

- **目标设备**：Quantum Fiber / Gemtek W1700K（Airoha AN7581/en7581，4 核 Cortex-A53，Wi-Fi 7 三频，UBI 存储）。
- **性质**：不是应用仓库，而是"固件配方 + CI 构建流水线"。所有定制都是**构建期施加的增量层**（feeds / config.diff / custom.sh / overlay / patches）；上游 OpenWrt 源码树在仓库中**一个字节都不存**。
- **固件基线**：[OpenWRT-fanboy/OpenW1700k](https://github.com/OpenWRT-fanboy/OpenW1700k)，`user/ubi2/settings.ini` 跟踪 **ubi2 分支最新 tip**（不要改回锁定 SHA，见踩坑 #2/#3）。
- **构建框架**：[w1700k/builds](https://github.com/w1700k/builds) fastbuild（Docker 镜像 `ghcr.io/w1700k/fastbuild_base` + ccache/staging/下载三级缓存）。
- **产物**：单个 `openwrt-airoha-an7581-gemtek_w1700k-ubi-squashfs-sysupgrade.itb`，发布到本仓库 GitHub Releases；tag 格式 `W1700K-OpenWrt_<yy.mm.dd-HH.MM.SS>_r<version_code>`（秒级时间戳，天然不冲突）。
- **默认主题**：**Argon**（用户硬性要求，2026-12-20 从 Aurora 切换；来源 feed 见 §2）。**不要改回 Aurora 或引入双主题。**
- **不含透明代理**：nikki / mihomo / OpenClash / honk 全部排除（用户决策，2026-12-20）。不要"顺手"加回。
- **Release 策略**：全部保留、不覆盖不删除（用户要求，2026-12-21）。

## 2. 仓库结构（改哪里看这里）

| 路径 | 作用 | 什么时候改它 |
|---|---|---|
| `user/ubi2/settings.ini` | 上游仓库 URL + 分支（当前跟踪 `ubi2`） | 更换基线源码时 |
| `user/ubi2/config.diff` | 完整 `.config`（CI 直接 `cp` 成 `.config`） | 增删软件包时（**依赖必须配齐**，见踩坑 #7） |
| `user/default/feeds.conf` | 软件源：官方 packages/luci + routing（锁 `openwrt-25.12`）+ **jjm2473/openwrt-third（Argon 主题唯一来源）** | 增删 feed 时 |
| `user/default/custom.sh` | 构建期定制脚本：打补丁 / i18n / 克隆 iStore 与 istoreos-diy 包 / 启用主题与中文 / 修上游缺陷 / 清包索引 | 改定制逻辑时 |
| `user/default/patches/` | 7 个补丁（30dBm 功率、usteer GCC15、4×i18n、单 wiphy） | 改包级行为时 |
| `user/default/po/zh_Hans/` | 中文翻译（`base-custom.po` 会追加进 luci-base 的 base.po） | 增改界面字符串时 |
| `user/default/files/` | rootfs overlay：`etc/uci-defaults/`（首启）、`etc/init.d/` + `usr/sbin/`（守护）、`etc/config/w1700k`、温度页 js | 改首启默认 / 守护 / 状态页时 |
| `.github/workflows/W1700K.yaml` | CI 流水线：触发 / 缓存 / 校验 / 发布 | 改构建行为时 |
| `AI/` | 本文档 | **每次修改后沉淀经验** |
| `BUG_REPORT.md` | 上游社区对随机重启/断网的根因调查（拷自 ymxs） | 只读参考 |

**执行顺序关键**（CI 内）：`feeds update/install -a` **先于** `custom.sh`。因此：feed 能提供的包走 feeds.conf；custom.sh 阶段才进树的包（iStore、istoreos-diy）只能 `git clone` 进 `package/`。**在 custom.sh 里加 feed 是无效的**（feeds 已跑完）。

## 3. 构建流水线（CI）

**触发**：`workflow_dispatch`（手动）+ cron `0 6 * * 1`（每周一 06:00 UTC = **14:00 HKT**；2026-12-21 起由每日改为每周）。

**步骤**（`W1700K.yaml` 内顺序）：

1. **Seed caches**：缓存为空时从 `ghcr.io/w1700k/fastbuild_base:base-bldcache-ubi2` 用 **tar 流**解出 ghcache/stcache/dlcache（`docker cp` 会死在镜像内相对符号链接上，见踩坑 #1）；seed 失败降级为 warning（冷编译仍可行）。
2. 下载 `distfeeds.list` / `vermagic.txt` 到 overlay 的 `etc/apk/`（apk 包源）。
3. **拉源码**：`git fetch && git checkout -f ubi2 && git reset --hard origin/ubi2`（分支名模式，此逻辑天然成立；裸 SHA 会坏，见踩坑 #3）。
4. **feeds**：`feeds.conf` 覆盖 `feeds.conf.default` → `feeds update/install -a`。
5. `cp config.diff .config`；`cp -r files/ .`（overlay 进源码树根，**构建期烤进 squashfs**，非运行时注入）。
6. **custom.sh**：i18n 补丁与 .po → iStore×4 克隆 → istoreos diy（dkml/luci-app-ota）克隆 → 修 USERID/ALIAS/iwinfo → 追加 `CONFIG_LUCI_LANG_zh_Hans` / `luci-theme-argon` / `luci-app-argon-config` → 清 `tmp/info`、`tmp/.packageinfo`。
7. `make defconfig` → **硬校验**：`luci-app-store`、`luci-theme-argon` 任一被 defconfig 静默丢弃即 `::error::` 失败（踩坑 #7）。
8. **force-clean** vendored 包与 argon 两包（防 seed 缓存的旧 stamp 跳过重编，踩坑 #11）→ `make -j$(nproc+1)`（失败回退 `-j1 V=s`）→ 产物校验。
9. **发布**：`gh release create`（tag 含秒级时间戳 + version_code）；**不删除旧 Release**（§5 策略）。构建结束保存最新 Actions 缓存并清理更旧的缓存（只清构建缓存，**不清产物**）。

**本地触发构建**：push 到 main 后通过 GitHub API `POST /repos/CTZ-CTZ/w1700k-custom-build/actions/workflows/W1700K.yaml/dispatches`（`ref=main`）。凭据取自本机 Windows 凭据管理器（`git credential fill`，账户 CTZ-CTZ）；**token 不得进入对话、日志或仓库文件**。

## 4. 部署与验证

**刷入**：Release 下载 `sysupgrade.itb` → LuCI「系统 → 备份/升级」或 `sysupgrade` 命令（可保留配置）。默认管理地址 `192.168.8.1`、root 无密码；WiFi `W1700K` / `12345678`。

**首启行为**（`files/etc/uci-defaults/`）：
- `99-w1700k-defaults`：检测 `/sysupgrade.tgz` 存在则跳过（**保留配置的升级不覆盖默认值**）；否则落地时区 Asia/Hong_Kong、LAN 192.168.8.1、中文、Argon（`mediaurlbase=/luci-static/argon`）、BBR、flow offloading、三频 WiFi 默认值。
- `99-w1700k-hotfix`：**不跳过**保留配置升级——每次开机强制 enable+start 三个守护脚本。

**刷后验证**（SSH）：

```sh
logread -e w1700k-cpufreq     # 应见 governor=ondemand 及各核频率窗口
cat /sys/devices/system/cpu/cpufreq/policy0/scaling_governor   # ondemand
logread -e w1700k-dnsmasq-guard   # 正常应无 "removing" 行
ls /etc/w1700k-crashlog/        # 守护与取证目录存在
```
界面应见：Argon 主题、全中文、状态页温度/风扇卡片、应用商店（iStore）。

## 5. 决策记录（没合入的东西，勿"修复"）

| 内容 | 决策 | 原因 |
|---|---|---|
| 锁定上游 SHA | 跟踪 ubi2 分支 | pin 的 `4e8f96b7` 在上游 12-20 rebase 后悬空（踩坑 #2） |
| ubi2-oc 超频版 | 不构建 | 用户排除；OC 有欠压随机重启史（BUG_REPORT.md） |
| nikki / mihomo / OpenClash / honk | 不含 | 用户排除；相关内核 eBPF 能力一并裁掉 |
| jjm2473 packages/luci feeds | 不用 | 官方 openwrt feeds 足够；**仅引入 openwrt-third，唯一目的 = Argon** |
| istoreos-files 包 | 不引入 | 属 iStoreOS 生态；首启/主题由我们自己的 uci-defaults 负责 |
| `/etc/apk/arch` | 不加 | 我们的固件无组件读它（iStoreOS 专有约定），加了是死文件 |
| Aurora 主题 | 已移除 | 用户要求"主题必须为 argon"（2026-12-20） |
| 删除旧 Release | 已移除 | 用户要求保留全部成果物（2026-12-21） |
| 每日构建 | 改每周（周一 14:00 HKT） | 用户要求（2026-12-21） |

## 6. 踩坑历史（现象 → 根因 → 修复 → 教训）

1. **冷缓存 seed 失败**：`docker cp` 从缓存镜像解目录时，遇镜像内相对符号链接（`stcache/host/bin/rust-cc-wrapper -> ../../../scripts/rust-cc-wrapper.sh`）直接报错。**修复**（commit `e617e5c`）：改 `docker run --entrypoint tar … -cf - <dir> | tar -xf -` 流式复制。**教训**：ymxs 的热缓存掩盖了此 bug，冷启动才暴露；seed 失败应降级为 warning 而非 fatal。
2. **锁定 SHA 悬空**：上游 12-20 把 ubi2 整体 rebase，pin 的 `4e8f96b7` 不再被任何分支引用，checkout 报 `unable to read tree`。**修复**（commit `c97d344`）：改跟踪 `ubi2` 分支 tip。**教训**：pin 保可复现但有悬空风险；分支跟踪永远可达，代价是上游坏 tip 会失败一次构建（等上游修复即可）。
3. **`git reset --hard origin/<裸SHA>` 必坏**：`REPO_BRANCH` 为裸 SHA 时 `origin/<sha>` 不是合法 ref。ymxs 仓库 #127–#133 七次构建全死在这一步。**教训**：workflow 的 fetch/checkout/reset 逻辑必须与 `REPO_BRANCH` 的格式匹配；我们用分支名后此路径天然成立。
4. **dnsmasq ALIAS/cache_rr 崩溃循环**：LuCI dns.js 的 Cache RR 选择器提供 `ALIAS`，dnsmasq 2.93 不认 → 保存一次 DHCP/DNS 页即 DHCP/DNS 全挂、procd 重试耗尽后实例死亡。**修复**：构建期 custom.sh 从 dns.js 删 `ALIAS` + 运行时 `w1700k-dnsmasq-guard`（S18 先于 dnsmasq S19，用 `dnsmasq --test` 逐条验证、自适应上游类型集）。**教训**：构建期与运行时两道防线都要有。
5. **上游默认 governor 改 performance**：上游 `2c1f4c3c`（2026-12-20）把内核默认 `CONFIG_CPU_FREQ_DEFAULT_GOV_*` 从 ondemand 改成 performance，同时 OPP 地板升到 700 MHz、暴露 1250–1400 MHz turbo OPP（boost 默认 0）。BUG_REPORT 将随机 panic 追溯到 performance 常驻态。**修复**：`w1700k-cpufreq`（S19）每次开机强制 ondemand（配置缺失也兜底）+ `up_threshold=85` / `sampling_down_factor=20` 减少跳顶档。**教训**：跟踪分支意味着上游策略变更直接流入固件，守护脚本是最后防线；**升级基线后先查上游是否动了调频/电压相关提交**。
6. **usteer GCC15 `-Werror=unused-result` 编译失败**：补丁 `901-usteer-check-pcap-return-values`。
7. **defconfig 静默丢 `luci-app-store`**：tar 的 `PACKAGE_TAR_XZ` 条件依赖传播到所有选 tar 的包。**修复**：config.diff 补 `CONFIG_PACKAGE_xz-utils=y` + defconfig 后 grep 硬校验（关键包缺失即 fail）。**教训**：所有"绝不能丢"的包（iStore、Argon 主题）都必须进硬校验清单。
8. **iwinfo `PKG_MIRROR_HASH` 与自身 tarball 不符**：上游写错哈希导致下载校验失败；custom.sh 删除该行。
9. **hardware-support USERID 组 ID 冲突**：导致 defconfig 失败；custom.sh 删除其 Makefile 中的 USERID 声明。
10. **单 wiphy 多 radio 状态页**：iwinfo 把 radio0/1 都解析到 2.4G netdev → LuCI 5G 页永远 "No data"；补丁 `998-single-wiphy` 改用 `phy0.1-ap0` 形式 ifname。
11. **seed 缓存旧 stamp 跳过重编**：stcache 持久化 staging_dir，vendored/补丁包的旧 stamp 会导致"无重编、无产物"。**修复**：make 前对 iStore×4、dkml、luci-app-ota、argon×2 强制 `make package/<p>/clean`。**教训**：任何源码在构建期变动（克隆/打补丁/feed 来源不同）的包都应进 force-clean 清单。
12. **busybox crond 不察觉新 crontab**：实机观察到心跳任务写入 `/etc/crontabs/root` 后干等 13 分钟不执行。**修复**：crashlog 安装 cron 后 `cron restart`。
13. **Aurora → Argon 迁移**（2026-12-20，用户要求）：Argon 由 `jjm2473/openwrt-third@main` feed 提供（ymxs 验证过的源）；首次对**官方 openwrt/luci feed（未锁分支）**构建一次通过（run 50629744172，release r39593）；首启 `mediaurlbase=/luci-static/argon`；workflow 硬校验与 force-clean 同步更新。
14. **GitHub 认证**：设备码流程两次超时；最终发现本机 Windows 凭据管理器已有有效 `git:https://github.com` 凭据（CTZ-CTZ，repo+workflow 权限）。**教训**：先查凭据管理器，再考虑设备码/PAT。
15. **Release 策略变更**（2026-12-21，用户要求）：每日构建 + 自动删旧 Release → 每周一构建 + 全部保留。workflow 中删除旧 Release 的逻辑已移除。

## 7. 常见修改速查

| 目标 | 改哪里 | 验证 |
|---|---|---|
| 换/加 LuCI 主题 | `feeds.conf`（源）+ `custom.sh` 启用段 + `99-w1700k-defaults` 的 `mediaurlbase` | defconfig 硬校验 grep + 首启界面 |
| 增删软件包 | `config.diff`（**连依赖一起**）或 custom.sh 克隆段 | defconfig 硬校验 + 产物 `.apk` 检查 |
| 改首启默认（IP/SSID/时区/主题…） | `files/etc/uci-defaults/99-w1700k-defaults` | 首启验证（注意保留配置升级会跳过） |
| 改守护参数 | `files/etc/config/w1700k` + `files/etc/init.d/*` | `logread -e w1700k-cpufreq` |
| 改/加翻译 | `po/zh_Hans/*.po`（base 域走 `base-custom.po` 追加） | 界面截图 |
| 改构建频率/缓存/发布策略 | `.github/workflows/W1700K.yaml` | Actions run 日志 |
| 换基线源码/分支 | `user/ubi2/settings.ini` | 完整构建 |
| 加 i18n 应用到新包 | `patches/` + `po/zh_Hans/` + custom.sh 安装段 | 对应页面中文 |

**通用纪律**：
- 所有改动走 overlay / 补丁 / 脚本层，**不直接改上游文件**（避免再被上游 force-push 打断——这是 ymxs README 的原则，本项目沿用）。
- 新增可执行脚本（init.d / uci-defaults / usr/sbin）必须 **755**：Windows 上 `core.fileMode=false` 不会自动记录，需 `git update-index --chmod=+x <path>` 后确认 `git ls-files -s` 显示 `100755`。
- 修改后：push → dispatch → 盯 `::error::` 注解与硬校验步骤；失败先拉对应 step 日志。
- 每次排障结束后，把"现象/根因/修复/教训"四行追加进 §6。

## 8. 上游与参考

- [OpenWRT-fanboy/OpenW1700k](https://github.com/OpenWRT-fanboy/OpenW1700k) — 固件基线。**force-push/rebase 频繁**；改基线相关配置前先查 tip（`git ls-remote` 或 API）是否动了调频/电压/DTS。
- [ymxs/w1700k-openwrt](https://github.com/ymxs/w1700k-openwrt) — 本项目定制层的取材来源；`BUG_REPORT.md` 拷自该仓库（欠压随机重启 + dnsmasq 断网根因调查）。
- [w1700k/builds](https://github.com/w1700k/builds) — fastbuild 框架、base 镜像、distfeeds。
- [jjm2473/openwrt-third](https://github.com/jjm2473/openwrt-third) — Argon 主题来源 feed。
- [linkease/istore](https://github.com/linkease/istore)、[istoreos/istoreos](https://github.com/istoreos/istoreos) — iStore 商店×4、dkml、luci-app-ota 来源。
- 本仓库 Releases — 历史固件全部保留，可回刷任意旧版。