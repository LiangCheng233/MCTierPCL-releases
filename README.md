# MCTierPCL Releases

本仓库仅提供 **MCTierPCL 无语音版（NoOopz）** 的发行附件、签名清单（ECDSA P-256）、在线引导安装脚本及 UI 热更新包（不含源码与私钥）。

> **独立第三方声明**：MCTierPCL 为独立第三方工具，**非 Minecraft / Mojang Studios / Microsoft 官方产品**，与上述机构无隶属、合作或认可关系。

## 认证与功能说明

- **身份验证**：自 `2.15.78` 起已剥离所有 `authlib-injector` / 第三方皮肤站与离线登录路径，**仅支持标准 Microsoft OAuth 正版验证与官方 Minecraft Services 所有权校验**，不收集、不保存用户密码。
- **联机方式**：基于 EasyTier 私人虚拟局域网进行 P2P 联机发现，并支持配合官方启动器 / PCL / HMCL 等外部启动器通过手动填写游戏内局域网端口共享连接（仅在验证为 Minecraft 服务时放行）。
- **安装与校验**：
  - 在线安装（无语音版）：下载最新 Release 中的 `Install-Latest-NoOopz.cmd` 双击运行
  - 离线验签：使用 `MCTierPCL-.html` 核对安装包与 `MCTierPCL.release.json`
  - 更新渠道：当前批次为内测通道（`internal: true`，未经过 Windows 发布者签名），所有安装包、清单与 UI 热更新包均经 ECDSA P-256 签名与 SHA-256 校验。
- **联系方式**：如有问题或反馈，请通过本仓库 GitHub Issues 联系维护者（`LiangCheng233`）。
