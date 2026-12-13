# TaCZ Fixes 枪包开发 Wiki

本页说明枪包可以使用的 TaCZ Fixes 扩展。适用于 **Minecraft 1.20.1 Forge** 与 **Minecraft 1.21.1 NeoForge**。

TaCZ 原生 JSON 字段仍按 TaCZ 的格式编写。本模组扩展字段放在同一 JSON 顶层的 `taczfixes` 对象里，只有专门说明的兼容字段例外。枪包资源更新后可按 `F3+T` 重载资源。

data 用于逐枪或逐配件调整。需要全局开关的功能仍受玩家配置控制，data 字段不会强行打开被全局关闭的功能。

## 目录结构

```text
tacz/<枪包>/
├── gunpack.meta.json
├── data/<namespace>/
│   ├── data/guns/<枪械>.json
│   ├── data/attachments/<配件>.json
│   ├── data/blocks/<枪械工作台>.json
│   ├── recipes/<配方>.json
│   ├── camo/<迷彩>.json
│   └── tacz_tags/attachments/allow_attachments/<标签>.json
└── assets/<namespace>/
    ├── display/attachments/<配件>.json
    ├── animations/<动画>.animation.json
    ├── scripts/<脚本>.lua
    ├── hud/<页面>.html
    └── camo/<着色器>.glsl
```