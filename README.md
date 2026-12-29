# MCTierPCL Releases

This repository hosts signed release artifacts for **MCTierPCL (NoOopz / no-voice edition)**, including ECDSA P-256 manifests, online installer script, and UI hot-update bundles (no source code or private keys are stored here).

> **Independent Third-Party Notice**: MCTierPCL is an independent, non-commercial, third-party tool based on the open-source [PCL-CE](https://github.com/PCL-Community/PCL-CE) project and [EasyTier](https://github.com/EasyTier/EasyTier). It is **not** an official Minecraft, Mojang Studios, or Microsoft product, and is **not** affiliated with, endorsed by, or approved by them.

## Application Overview & Authentication Flow (English)

- **Purpose**: A personal, non-commercial Windows desktop launcher and private P2P LAN discovery tool used by the maintainer and a small group of friends for Minecraft Java Edition multiplayer.
- **Microsoft Authentication & Ownership Verification**:
  - Uses Microsoft's official **OAuth 2.0 Device Code flow** as a public client (no embedded client secret).
  - Exchanges tokens strictly through official Microsoft / Xbox Live / XSTS / Minecraft Services endpoints to authenticate the player and verify legitimate Minecraft Java Edition ownership before enabling gameplay.
  - Does **not** collect, transmit, store, or display password inputs for Microsoft accounts, and does **not** mimic official Microsoft/Mojang login pages.
- **Compliance & Material Changes (v2.15.78+, current: v2.15.83)**:
  - Removed `authlib-injector.jar` injection, Yggdrasil / third-party authentication UI and API branches (`add-auth`, `auth-login`), LittleSkin / MuAlliance presets, and CSL avatar fallbacks.
  - Disabled offline (`Legacy`) profile launch and enforced `McLoginType.Ms` ownership verification in both the UI and launcher core (`StudioGame.cs`, `StudioActions.cs`, `ModProfile.cs`, `ModLaunch.cs`).
  - Does **not** borrow third-party Azure Application (Client) IDs.
  - Capes & cosmetics: displays only official capes legitimately owned by the signed-in player via the official Minecraft profile. Does **not** sell, resell, distribute, or enable any third-party or custom capes.
- **Networking & External Launchers**:
  - Private P2P virtual LAN rooms powered by EasyTier (encrypted with a user-supplied shared secret).
  - Supports external launcher LAN port sharing (official Minecraft Launcher / PCL / HMCL) by entering the in-game LAN port, forwarding only verified Minecraft servers.
- **Distribution & Integrity Verification**:
  - Online installer (NoOopz): download and run `Install-Latest-NoOopz.cmd` from the latest Release.
  - Offline verification: open `MCTierPCL-.html` to verify the installer against `MCTierPCL.release.json`.
  - Current releases are internal test builds (`internal: true`, not Windows Authenticode-signed); all installers, manifests, and UI bundles are verified with ECDSA P-256 signatures and SHA-256 checksums.
- **Website**: https://lcxiaopu.com
- **Maintainer Contact**:
  - Email: `wujin20080301@outlook.com`
  - GitHub Issues: https://github.com/LiangCheng233/MCTierPCL-releases/issues

---

## 中文说明

本仓库仅提供 **MCTierPCL 无语音版（NoOopz）** 的发行附件、签名清单（ECDSA P-256）、在线引导安装脚本及 UI 热更新包（不含源码与私钥）。

> **独立第三方声明**：MCTierPCL 为基于开源 [PCL-CE](https://github.com/PCL-Community/PCL-CE) 与 [EasyTier](https://github.com/EasyTier/EasyTier) 的独立第三方非商业工具，**非 Minecraft / Mojang Studios / Microsoft 官方产品**，与上述机构无隶属、合作或认可关系。

### 认证与功能说明

- **身份验证与所有权校验**：仅使用标准 **Microsoft OAuth 2.0 设备代码流**（公共客户端，无内置 Client Secret），经官方 Xbox Live / XSTS / Minecraft Services 接口校验合法正版所有权后才允许启动游戏；不收集、不保存用户密码，不仿冒官方登录界面。
- **合规整改记录（自 `2.15.78` 起，当前 `2.15.83`）**：已移除 `authlib-injector.jar` 注入、Yggdrasil / 第三方皮肤站登录入口及预设、LittleSkin 头像兜底请求，并禁用离线（`Legacy`）启动路径；不借用他人 Azure AppID。
- **披风与外观**：仅通过官方 Minecraft 档案展示已登录玩家合法拥有的官方披风，不售卖、不分发、不启用任何第三方或自定义披风。
- **联机方式**：基于 EasyTier 私人虚拟局域网（需共享密钥）进行 P2P 联机发现，并支持配合官方启动器 / PCL / HMCL 等外部启动器手动填写游戏内局域网端口共享连接（仅在验证为 Minecraft 服务时放行）。
- **安装与校验**：
  - 在线安装（无语音版）：下载最新 Release 中的 `Install-Latest-NoOopz.cmd` 双击运行
  - 离线验签：使用 `MCTierPCL-.html` 核对安装包与 `MCTierPCL.release.json`
  - 更新渠道：当前批次为内测通道（`internal: true`，未经过 Windows 发布者签名），所有安装包、清单与 UI 热更新包均经 ECDSA P-256 签名与 SHA-256 校验。
- **官网**：https://lcxiaopu.com
- **联系方式**：
  - 邮箱：`wujin20080301@outlook.com`
  - GitHub Issues：https://github.com/LiangCheng233/MCTierPCL-releases/issues
