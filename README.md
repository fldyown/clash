# Clash Verge Rev 使用教程｜Mihomo 内核 + 魔戒机场订阅（2026）

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey)](#客户端)
[![Price](https://img.shields.io/badge/计费-按量计费%20不限时间-green)](https://mojie.app/register?aff=Pvs1RARA)

> **新手教程**：在 Windows / macOS / Linux 安装 Clash Verge Rev，导入订阅即可上网，无需手写 YAML。

👉 **[注册魔戒机场 · 按量计费，不限时间](https://mojie.app/register?aff=Pvs1RARA)**

---

## 目录

- [三个名字的关系](#三个名字的关系)
- [快速开始](#快速开始)
- [客户端](#客户端)
- [常见问题](#常见问题)
- [魔戒机场](#魔戒机场)

---

## 三个名字的关系

- **Clash Verge Rev**：桌面图形客户端（Tauri），新手直接装它，内置并自动管理内核。
- **Mihomo**：代理内核，即原 Clash Meta 改名后的活跃分支（[mihomo-org/mihomo](https://github.com/mihomo-org/mihomo)），支持 VMess、VLESS、Trojan、Hysteria2、AnyTLS 等。
- **Clash Meta**：内核旧称，也泛指使用该内核的客户端。

一句话：**装 Clash Verge Rev（Mihomo 内核），导入订阅就能用**，两者是「界面」与「内核」的关系，不存在谁替换谁。

---

## 快速开始

1. **注册获取订阅**：打开 [魔戒机场注册页](https://mojie.app/register?aff=Pvs1RARA)，按需购买流量包（不限使用时间），在用户中心「订阅中心」复制 Clash 订阅链接。
2. **安装客户端**：从 [Clash Verge Rev Releases](https://github.com/clash-verge-rev/clash-verge-rev/releases) 下载对应安装包：Windows 选 `.exe`/`.msi`，macOS 按芯片选 `.dmg`，Linux 选 `.deb`/`.rpm`/AppImage。
3. **导入并启用**：打开客户端 →「订阅」→ 粘贴链接导入 →「代理」选择节点或自动选择 → 开启**系统代理**；应用不读系统代理时（游戏、终端）再改用 **TUN** → 打开 ChatGPT / YouTube 验证。

👉 **[还没有订阅？立即注册](https://mojie.app/register?aff=Pvs1RARA)**

---

## 客户端

| 平台 | 客户端 | 说明 |
|------|--------|------|
| Windows / macOS / Linux | [Clash Verge Rev](https://github.com/clash-verge-rev/clash-verge-rev) | 本教程主推，Mihomo 内核 |
| Windows / macOS / Linux | [Mihomo Party](https://github.com/mihomo-party-org/mihomo-party) | 另一款 Mihomo 图形客户端 |
| Android | [FlClash](https://github.com/Getmii/FlClash) | 开源，Mihomo 内核，维护活跃 |
| Android | [Clash Meta for Android](https://github.com/MetaCubeX/ClashMetaForAndroid) | 老牌客户端，更新较慢 |
| iOS | [Stash](https://stash.ws/) | 付费 |
| OpenWrt | [OpenClash](https://github.com/vernesong/OpenClash) | 路由器全局代理 |

> 具体版本与兼容性以各仓库最新 Release 为准。日常用**规则模式**即可：国内直连、境外代理；全局模式仅临时使用。AI 服务优先香港/日本/美国节点，流媒体优先日本/新加坡/美国节点。

---

## 常见问题

<details>
<summary><b>Clash Meta 和 Clash Verge Rev 什么关系？</b></summary>
Clash Meta 是内核旧称，现名 Mihomo；Clash Verge Rev 是带图形界面的客户端，使用 Mihomo 内核。两者不冲突，装后者即可。
</details>

<details>
<summary><b>需要手写 config.yaml 吗？</b></summary>
不需要。导入机场订阅会自动生成节点和策略组，只有自定义分流时才需要编辑。
</details>

<details>
<summary><b>订阅导入失败？</b></summary>
确认链接完整未过期，并先在浏览器打开订阅链接，看是否返回 YAML 而非错误页。
</details>

<details>
<summary><b>国外能开，国内变慢？</b></summary>
切回规则模式，检查是否误开全局代理；正常应命中国内域名与 GEOIP,CN 直连。
</details>

<details>
<summary><b>ChatGPT / Netflix 打不开？</b></summary>
换不同地区节点并更新订阅；这类服务对节点 IP 敏感，支持范围以机场说明为准。
</details>

---

## 魔戒机场

**[魔戒机场](https://mojie.app/register?aff=Pvs1RARA)** 按量计费：买的是流量而非时长，不限使用时间、不限设备、不限速。

| 流量 | 价格 | 适合 |
|------|------|------|
| 130G | ¥19.90 | 首次试用 |
| 210G | ¥29.90 | 日常使用 |
| 420G | ¥52.00 | 性价比之选 |

👉 **[完整套餐与使用说明](https://github.com/fldyown/mojie)** ｜ **[立即注册](https://mojie.app/register?aff=Pvs1RARA)**

![魔戒机场套餐](assets/pricing.png)

---

<sub>免责声明：本项目仅作技术教程与信息分享，请遵守所在地法律法规及服务条款。</sub>