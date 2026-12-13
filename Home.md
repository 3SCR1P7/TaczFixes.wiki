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

### 槽位适配器 data

可在 `data/<namespace>/data/slot_adapters/<适配器>.json` 为 TaCZ 槽位适配器声明原生配件 modifier。文件结构使用 TaCZ 原生 `AttachmentData` 格式，不包 `taczfixes` 对象。适配器被选中且对应槽位装有配件时，modifier 才会应用。

```json
{
  "modifier": {
    "damage": { "addend": 1.0 },
    "armor_ignore": { "addend": 0.05 }
  }
}
```

## 枪械工作台电量与配方

枪械工作台方块 data 可在 `taczfixes` 中配置自动合成电量与时间。

```json
"taczfixes": {
  "power_max": 100000,
  "consumption": 100,
  "time_base": 0.0,
  "time_per_type": 0.25,
  "time_per_item": 0.05,
  "cooldown": 0.1
}
```

在 `tacz:gun_smith_table_crafting` 配方中也可加入 `taczfixes` 块：

| 字段 | 说明 |
| --- | --- |
| `consumption_manually` | 手动合成所需 FE，不足时不能合成 |
| `consumption_auto` | 自动合成额外 FE/t，不足时暂停并保留进度 |
| `crafting_time` | 合成时间修正，可为正数或负数 |

示例见 [`example_crafting_data.json`](../example/example_crafting_data.json) 与 [`example_recipe.json`](../example/example_recipe.json)。

## 枪包依赖声明

枪包 `gunpack.meta.json` 可用 `dependencies` 声明所需模组及 Maven 版本范围：

```json
{
  "namespace": "mypack",
  "dependencies": {
    "tacz": ">=1.1.0",
    "some_compat_mod": "[2.0,3.0)"
  }
}
```

依赖信息用于枪包管理界面显示缺失模组或版本不匹配提示，不会阻止枪包资源加载。

## 调试与常见问题

- 修改资源后按 `F3+T`。仍无效时检查 data 文件路径、命名空间、枪械 id 与文件名是否一致。
- 只把 TaCZ Fixes 扩展字段放入 `taczfixes`，不要把它们替换或覆盖 TaCZ 原生 data 对象。
- 自定义模式写在 `taczfixes.fire_mode`，原生模式列表仍是枪械顶层 `fire_mode`。
- 配件槽位不可用时检查槽位依赖、冲突、`allow_attachments`、黑白名单和模型挂载组名称。
- 配件动画不运行时，检查 display 中的动画资源 id、状态机资源 id、动画键名、骨骼名和配件模型基础姿势。
- Lua 脚本错误可在 `logs/latest.log` 搜索 `taczfixes`。动画状态机失败会停用对应实例并回退静态配件渲染。
- PBR 无效果时，检查底色贴图资源 id、`_s.png`／`_n.png` 文件名以及配置页中的 PBR 开关。

## 示例索引

| 示例 | 内容 |
| --- | --- |
| [`example_gun_data.json`](../example/example_gun_data.json) | 枪械扩展 data |
| [`example_attachment_data.json`](../example/example_attachment_data.json) | 配件扩展 data |
| [`example_attachment_display.json`](../example/example_attachment_display.json) | 配件 display 扩展 |
| [`example_attachment_animations.json`](../example/example_attachment_animations.json) | 基岩版动画 |
| [`example_attachment_state_machine.lua`](../example/example_attachment_state_machine.lua) | 配件动画状态机 |
| [`example_logic.lua`](../example/example_logic.lua) | 枪械 Lua 逻辑机 |
| [`example_custom_hud.html`](../example/example_custom_hud.html) | ApricityUI HTML HUD |
| [`grip_emx_bipod`](../example/grip_emx_bipod/README.md) | 配件动画完整案例 |
| [`camo_example_pack`](../example/camo_example_pack/README.md) | 动态迷彩完整枪包 |
```json
"taczfixes": {
  "animation": "mypack:grip_animation",
  "state_machine": "mypack:grip_state_machine",
  "state_machine_param": { "deploy_when_crouching": false }
}
```

对应文件位于 `assets/mypack/animations/grip_animation.animation.json` 与 `assets/mypack/scripts/grip_state_machine.lua`。动画采用 TaCZ 基岩版格式。动画变换是基础模型姿势上的增量。`position` 使用像素单位，1 格等于 16 像素，`rotation` 使用角度。

状态机脚本返回模块表。状态回调包括 `entry(this, context)`、`update(this, context)` 和 `transition(this, context, input)`。常用上下文接口包括：

- `context:runAnimation(name, track, blending, playType, transition)`
- `context:stopAnimation(track)`、`context:isStopped(track)`
- `context:ensureTrackLineSize(count)`、`context:ensureTracksAmount(line, count)`、`context:getTrack(line, track)`
- `context:trigger(input)`、`context:getStateMachineParams()`
- `context:isCrawl()`、`context:isCrouching()` 等玩家状态查询

播放类型使用 `LOOP`、`PLAY_ONCE_STOP` 或 `PLAY_ONCE_HOLD`。每个配件槽位和视角分别创建独立状态机实例。

配件动画还能驱动 TaCZ 枪械的这些功能组，即使配件模型中没有这些骨骼，本模组也会补充占位组：

| 功能组 | 用途 |
| --- | --- |
| `camera` | 镜头旋转与手部动画 |
| `root` | 整枪平移、旋转和缩放 |
| `lefthand_pos`、`righthand_pos` | 第一人称左右手位置 |

使用握把腕部定位时，配件模型可以提供 `grip_hand` 组作为腕部锚点。枪械模型还需要对应配件类型的 `<type>_pos` 挂载组，以及枪械 `lefthand_pos` 手臂动画组。
