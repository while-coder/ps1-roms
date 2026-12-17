# PS1 ROMs

GameEmulator 的 PlayStation 游戏目录和可公开获取的自制光盘镜像。仓库结构沿用街机 ROM 库。

- `catalog.json` 包含游戏条目和依赖文件，`rom_url_base` 指向 `roms/`。
- `roms/` 保存所列镜像。CHD 可以独立加载。CUE 条目通过 `dependencies` 引用 `dependency_files` 中的 BIN，下载器会检查每个文件的大小和 SHA-256。
- `source-notices/` 保存上游许可证。每个条目的 `source_url` 指向对应源码版本。

## 游戏来源

- VoXide v0.1.11（CUE/BIN）由 Bonnie Studios 开发，保留发布镜像的原始内容。[源码](https://github.com/EBonura/voxide/tree/0ad45c42b13e9973c032541f933499c22ed9d581) · [发布镜像](https://github.com/tuuchen/ai-game-portal-ps1/releases/tag/ps1-homebrew-2026-09-14) · [许可证](source-notices/VoXide-LICENSE.txt)
- Cortex Ignition Tech Demo（CHD）由 Bonnie Studios 开发，以 chdman 从 2026-09-05 的发布镜像转换。[作者发布页](https://bonnie-studios.itch.io/cortex-ignition) · [源码](https://github.com/EBonura/PSoXide-editor/tree/0f12f4d8f5ebaf2ab3bdf0bd1a7a0469166d7c58) · [许可证](source-notices/CortexIgnition-LICENSE.txt)
