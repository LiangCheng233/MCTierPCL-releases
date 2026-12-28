# MCTierPCL Releases

本仓库仅用于存放 MCTierPCL 发行附件、签名清单（ECDSA P-256）、在线引导安装脚本及 UI 热更新包（不含源码与私钥）。

- 在线安装（含 Oopz 语音）：下载最新 Release 中的 `Install-Latest.cmd` 双击运行
- 在线安装（无语音版）：下载最新 Release 中的 `Install-Latest-NoOopz.cmd` 双击运行
- 离线验签：使用 `MCTierPCL-验签.html` 核对安装包与 `MCTierPCL.release.json`

> 说明：当前批次为内测通道（`internal: true`，未经过 Windows 发布者签名），已完成项目 ECDSA 公钥签名与 SHA-256 校验。