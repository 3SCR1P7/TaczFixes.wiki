# TaCZ Fixes Wiki

欢迎来到TaCZ Fixes Wiki。

## 在开始之前

这些内容显然需要安装TaCZ Fixes 扩展模组。适用于 **Minecraft 1.20.1 Forge** 与 **Minecraft 1.21.1 NeoForge**。

若没有特殊说明，本 Wiki 内所有内容指的均是TaCZ Fixes 最新版本。

本模组扩展字段放在同一 JSON 顶层的 `taczfixes` 对象里，只有专门说明的兼容字段例外。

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

```json
{
  "ammo_amount": 30,
  "taczfixes": {
    "fire_noise": 30,
    "bullet_penetration": 1.0
  }
}
```