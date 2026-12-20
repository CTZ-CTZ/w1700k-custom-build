# W1700K 定制 OpenWrt 固件

适用于 **Quantum Fiber / Gemtek W1700K** 的定制 OpenWrt 固件构建工程。

> 🔧 **个人自用项目**：针对自有设备与个人使用习惯定制，不做通用性承诺，不保证持续维护与技术支持；固件按"现状"提供，刷写风险自负。

> ⚠️ 仅适用于 Quantum Fiber / Gemtek W1700K，请勿刷入其他型号设备。

## 运行效果

![实机运行截图：Argon 主题状态页](docs/running.png)

实机运行正常（r39593，2026-12-21 刷入）：Argon 主题、全中文界面、状态页温度/风扇监控、iStore 应用商店均工作正常。

## 源码

- 固件基线：[OpenWRT-fanboy/OpenW1700k](https://github.com/OpenWRT-fanboy/OpenW1700k)，跟踪 `ubi2` 分支最新提交，每次构建拉取（见 `user/ubi2/settings.ini`）
- 构建框架：[w1700k/builds](https://github.com/w1700k/builds) fastbuild（Docker 基础镜像 + 三级缓存）
- 定制参考：[ymxs/w1700k-openwrt](https://github.com/ymxs/w1700k-openwrt)（补丁、翻译、custom.sh、CI 流程）

## 功能

- Argon LuCI 主题（首次启动默认启用，来自 jjm2473/openwrt-third feed）
- iStore 应用商店（linkease/istore，apk 模式）
- LuCI 与内置 Airoha 应用（wifi7 / fancontrol / npu / flowsense）全中文界面
- LuCI 状态页显示 CPU / 主板 / 10G PHY / WiFi 温度与风扇转速
- iStoreOS diy 包：dkml 内核模块管理、OTA 刷机页面
- 无线发射功率提升至 30dBm（`610-w1700k-cn-us-power-30` 补丁，请遵守当地法规）
- dnsmasq 防护：构建期移除 LuCI 会写入的 `ALIAS` RR 类型，避免保存 DNS 页后 DHCP/DNS 全挂
- 稳定性守护（源自 ymxs，见 BUG_REPORT.md）：开机强制 ondemand 调频（对冲上游 ubi2 分支 2c1f4c3c 起的 performance 默认）、dnsmasq 运行时 cache_rr 校验、pstore 崩溃转储取证、心跳监测；保留配置的升级后自动重新启用
- 默认启用 BBR 与软件/硬件 NAT 加速
- 首启默认：Asia/Hong_Kong 时区、192.168.8.1、SSID `W1700K` / 密码 `12345678`（保留配置的升级不覆盖）
- 不含透明代理（未集成 OpenClash / nikki / mihomo）

## 构建

GitHub Actions 手动触发，或每周一 14:00（UTC+8）自动构建。历史版本的 Release 与固件产物全部保留，不覆盖、不删除。
产物：`openwrt-airoha-an7581-gemtek_w1700k-ubi-squashfs-sysupgrade.itb`，发布到 Releases。

## 刷写

1. 从 Releases 下载 `sysupgrade.itb`
2. 在已运行的 OpenWrt 上：LuCI → 系统 → 备份/升级固件 → 刷写（可选保留配置）
3. 首次启动后访问 `192.168.8.1`，root 无密码

## 目录结构

```
user/default/           两个 profile 共用的定制层
  settings 之外：feeds.conf（官方源 + jjm2473/openwrt-third 提供 Argon 主题）、custom.sh（克隆包/打补丁/装翻译）
  patches/              7 个补丁（功率/编译修复/i18n/单 wiphy）
  po/zh_Hans/           中文翻译
  files/                rootfs overlay（uci-defaults 首启脚本、温度页组件、稳定性守护 init 脚本）
user/ubi2/              profile：settings.ini（跟踪 ubi2 分支最新提交）+ config.diff（.config）
.github/workflows/      构建流水线（每周一 14:00 自动）
AI/                     面向 AI/新维护者的指南（部署过程、踩坑历史、修改速查）
```

## 许可与致谢

GPL-2.0-only。感谢 OpenWrt、OpenW1700k、ymxs/w1700k-openwrt、w1700k/builds、
istoreos、linkease、jjm2473（openwrt-third / Argon 主题源）等上游项目。
