# TaCZ Fixes Wiki

本页说明枪包可以使用的 TaCZ Fixes 扩展。适用于 **Minecraft 1.20.1 Forge** 与 **Minecraft 1.21.1 NeoForge**。

TaCZ 原生 JSON 字段仍按 TaCZ 的格式编写。本模组扩展字段放在同一 JSON 顶层的 `taczfixes` 对象里，只有专门说明的兼容字段例外。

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

上面的 JSON 仅演示字段位置。实际文件中应保留合法的 TaCZ 字段和值。

## 枪械 data 扩展

枪械扩展放在 `data/<namespace>/data/guns/<枪械>.json` 的 `taczfixes` 对象内。省略的字段通常使用模组配置中的默认值。

| 字段 | 作用 |
| --- | --- |
| `allow_shooting_underwater` | 覆盖是否允许水下开火。`true` 强制允许，`false` 强制禁止 |
| `fire_noise` | 每发开火增加的基础噪音值。省略时使用配置页中的枪械类型默认值 |
| `bullet_penetration` | 方块穿透倍率。填写后覆盖按枪械类型选取的倍率 |
| `pierce_damage_reduction` | 穿透预算消耗时的伤害衰减比例，范围 0 到 1 |
| `muzzle_heat` | 覆盖此枪的枪管热效应规则 |
| `smoke` | 覆盖此枪的枪口余烟停火时间、档位阈值和烟雾强度 |
| `pbr_material` | 没有 `_s.png` 材质贴图时的逐枪 PBR 材质参数 |
| `light` | 覆盖开火、爆炸和子弹动态光照参数 |
| `bullet_ricochet` | 覆盖此枪的跳弹规则 |
| `fire_mode` | 声明自定义开火模式 |
| `damage_by_distance` | 使用函数定义随飞行距离变化的伤害倍率 |
| `recoil_multiplier` | 按连射序号和开火模式调整后坐力 |
| `inaccuracy_multiplier` | 按姿势和移动状态配置连射散布惩罚 |
| `jump_inaccuracy` | 调整滞空时的散布倍率与变化速度 |
| `limb_factor` | 设置四肢命中伤害倍率 |
| `fire_knockback` | 调整开火时的玩家后坐击退 |
| `aiming_stamina` | 覆盖瞄准耐力、屏息和瞄准晃动参数 |
| `stamina` | 覆盖开火等动作的耐力消耗与恢复倍率 |
| `dual_wield` | 覆盖双持资格、双持倍率、手臂定位和双持动画选项 |
| `attachment_slots` | 为枪械定义额外配件槽位 |
| `pos_alter` | 为指定槽位启用位置调整滑条并指定范围 |
| `refit_point` | 设置这把枪可用于改装的点数 |
| `bullet_in_barrel` | 调整逐发装填换弹时额外装入或减少的弹数 |
| `allow_animation_zoom` | 是否让加速拉栓或换弹同步加速动画 |
| `charge` | 定义枪械 FE 电量上限、开火消耗和显示方式 |
| `durability` | 定义枪械耐久、损耗、归零行为和修复规则 |
| `blocking` | 定义枪口靠近方块或实体时的模型避让与开火限制 |
| `suppression` | 覆盖此枪造成的近失弹压制效果 |
| `aiming_stamina` | 配置枪械的瞄准耐力消耗、恢复和晃动 |
| `stamina` | 配置枪械的耐力消耗、恢复倍率 |
| `enchantment_ability` | 覆盖此枪在附魔相关功能中的能力值 |
| `custom_hud` | 关联 ApricityUI HTML HUD 页面 |

### 枪械 data 示例

```json
{
  "taczfixes": {
    "fire_noise": 35,
    "bullet_penetration": 1.2,
    "pierce_damage_reduction": 0.5,
    "muzzle_heat": {
      "max": 1000,
      "per_shot": 40,
      "decrease": 25
    },
    "smoke": {
      "spare_time": 500,
      "few": { "trigger": 4, "duration": 260, "density": 1.0 },
      "medium": { "trigger": 7, "duration": 390, "density": 1.0 },
      "heavy": { "trigger": 10, "duration": 520, "density": 1.0 }
    }
  }
}
```

### 方块穿透与跳弹

方块穿透预算根据子弹伤害、护甲穿透、枪械类型倍率、配置中的穿透倍率、实体穿透属性和方块硬度计算。其主要形式为：

```text
预算 = sqrt(伤害) × (1 + armor_ignore) × 枪械穿透倍率
       × 随机倍率 × (1 + 0.2 × pierce) × 全局穿透倍率

方块消耗 = 方块厚度 × (sqrt(硬度) + 0.1 × 硬度 + 1)
```

`bullet_penetration` 覆盖枪械类型倍率。若未填写，则使用“方块穿透”配置页中的类型倍率。每发子弹的随机倍率范围由配置中的穿透浮动决定。附件的 `bullet_penetration` modifier 可继续调整最终倍率。爆炸弹药不触发本模组的方块穿透。

`pierce_damage_reduction` 决定预算消耗时伤害下降的程度。预算消耗比例为 `spent / total`，伤害倍率按 `1 - pierce_damage_reduction × spent / total` 计算。设为 `0` 时穿透不降低伤害，设为 `0.5` 时预算耗尽后仍保留一半伤害。

小于 `0.1` 格的方块厚度按 `0.1` 格计算。启用“实体穿透接管”时，实体与玻璃也使用同一预算。该开关位于全局“方块穿透”配置页。爆炸弹药不使用此穿透机制。

```json
"bullet_ricochet": {
  "enable": true,
  "min_angle": 35.0,
  "max_angle": 80.0,
  "chance_min": 0.1,
  "chance_max": 1.0,
  "block_tags": ["#minecraft:mineable/pickaxe"],
  "reflect_angle_ratio_min": 0.8,
  "reflect_angle_ratio_max": 1.0,
  "top_bottom_enable": false
}
```

未填写的跳弹字段回退到配置页的全局值。具体字段含义与默认值以游戏内“跳弹机制”配置页为准。跳弹对穿透有优先级。

### 距离伤害函数

`damage_by_distance` 接管 TaCZ 原生的距离伤害调整。`effective_range` 是优势射程，可被配件的射程属性调整。函数中的 `x` 是飞行距离减去有效射程，`y` 是最终伤害倍率。

```json
"damage_by_distance": {
  "effective_range": 25,
  "function": "if (x >= 80) then y = 0.25 else y = 1.0 - x / 100 end"
}
```

函数使用 TaCZ 的 Lua 数值表达式求值形式。请确保所有分支都给 `y` 赋值。

### 自定义开火模式

TaCZ 原生顶层 `fire_mode` 数组仍用于启用原生模式。本模组自定义模式放在 `taczfixes.fire_mode`，以自定义 id 为键。

```json
"taczfixes": {
  "fire_mode": {
    "burst3": {
      "type": "burst",
      "burst_data": {
        "continuous_shoot": false,
        "count": 3,
        "bpm": 900,
        "min_interval": 0.3
      },
      "adjust": {
        "damage": 0,
        "rpm": 0,
        "speed": 0,
        "knockback": 0,
        "armor_ignore": 0,
        "head_shot_multiplier": 0,
        "aim_inaccuracy": 0,
        "other_inaccuracy": 0
      },
      "icon": "mypack:slot/burst3"
    },
    "brainy": { "type": "brainy" }
  }
}
```

`type` 支持 `auto`、`semi`、`burst` 和 `brainy`。`brainy` 在按下开火键时射击一次，松开时立即补射一次。`burst_data` 可使用上面的平铺格式，也可在其中嵌套 TaCZ 原生 `burst_data` 对象。`min_interval` 的单位为秒。`adjust` 使用 TaCZ 开火模式调整字段。`icon` 是资源 id，缺省时使用模式类型的默认图标。

附件可用 `fire_mode_enable` 和 `fire_mode_disable` 解锁或禁用 TaCZ 原生 `auto`、`semi`、`burst` 模式。它们用于切换原生模式可用性，不用于声明新的自定义模式。

### 后坐力与连射散布

```json
"recoil_multiplier": {
  "auto": {
    "window": 200,
    "modifiers": [
      { "count": 1, "pitch_multiplier": 2.0, "yaw_multiplier": 1.5 },
      { "count": [2, 4], "pitch_multiplier": 1.4, "yaw_multiplier": 1.2 },
      { "count": [5], "pitch_multiplier": 0.8, "yaw_multiplier": 0.8 }
    ]
  }
},
"inaccuracy_multiplier": {
  "stand": {
    "cooldown_delay": 100,
    "cooldown_speed": 0.1,
    "max_stack": 20,
    "shot_percent": 0.03,
    "shot_addend": 0.02
  },
  "aim": {
    "cooldown_delay": 80,
    "cooldown_speed": 0.12,
    "max_stack": 10,
    "shot_percent": 0.02,
    "shot_addend": 0.01
  }
}
```

后坐力配置可按 `auto`、`semi`、`burst` 分开设置。`window` 单位为毫秒，省略时复用模组通用停火判断。`count` 可以是单发序号、闭区间 `[2, 4]`、从指定序号开始 `[5]`，或指定间隔步长 `[5, "infinite", 5]`。列表后匹配的项覆盖先前匹配项。

连射惩罚可按 `stand`、`aim`、`lie`、`sneak`、`move` 设置。`cooldown_delay` 单位为毫秒，`cooldown_speed` 是每 tick 的恢复比例。未定义的姿势使用默认配置或站立项。

### 枪口热效应与余烟

`muzzle_heat` 中 `max` 是热量上限，`per_shot` 是每发增加量，`decrease` 是停火后每 tick 的散热量。存在此对象时使用本模组的枪口热效应规则。省略单个字段时使用配置页默认值。省略整个对象时，若 TaCZ 原生枪械过热已配置则沿用原生过热，否则使用本模组默认规则。

`smoke.spare_time` 是自定义停火宽容时间，单位毫秒。省略时按 RPM 使用通用停火判断。`few`、`medium`、`heavy` 分别用于少量、中量和大量余烟，每档可设置：

| 子字段 | 说明 |
| --- | --- |
| `trigger` | 触发该烟雾档位的连射发数 |
| `duration` | 持续时间，单位毫秒 |
| `density` | 密度倍率，数值越高出烟越密，设为 0 可关闭该档烟雾 |

余烟粒子类型由模组提供，data 字段用于调整内置档位，不接受自定义粒子 id。功能总开关和通用参数位于配置页“视觉效果 → 枪口余烟”。

### 其它枪械扩展字段

| 字段 | 子字段或行为 |
| --- | --- |
| `fire_knockback` | `power`、`power_sneak`、`multiplier_semi`、`multiplier_burst` |
| `jump_inaccuracy` | `multiplier` 调整滞空散布倍率，`speed` 调整倍率变化速度 |
| `aiming_stamina` | `consumption_multiplier`、`recovery_multiplier`、`recovery_delay`、`min_stamina_to_aim`、`hold_breath_consumption_multiplier`、`weight_consumption`、`sway_amplitude`、`sway_speed`、低耐力和姿势相关晃动字段、`melee_cost`、`shoot_cost` |
| `stamina` | `consumption_multiplier` 与 `recovery_multiplier` |
| `bullet_in_barrel` | 逐发装填换弹时，额外装入 `min(换弹前弹药数, 字段值)`。负数会减少装填量 |
| `charge` | `power_max`、`fire_consumption`、`replace_ammo_hud`、`blocking_fire`、`durability_bar`、`overheat_bar` |
| `durability` | `durability`、`fire_consumption`、`damage_action`、`repair_material`、`repair_value`、`allow_merge`、`durability_bar`。耗尽行为支持 `remove`、`disable`、`none` |
| `blocking` | `enable`、`distance_max`、`distance_min`、`angle`、`back_off`、`offset_yaw`、`deflection`、`disable_fire`、`disable_aiming`、`facing`、`facing_dual_wield` |
| `suppression` | `enable`、`detection_range`，以及 `exposure`、`blur`、`darken` 各自的 `strength`、`duration`，模糊与变暗另有 `range` |
| `light` | `fire`、`explosion`、`bullet` 各自可设 `time` 毫秒、`level_max`、`level_min` 和可选 `color`（`#RRGGBB`） |
| `dual_wield` | `enable`、`recoil_multiplier`、`inaccuracy_multiplier`、专注瞄准倍率、手部位置偏移、`reload_animation`、`movement_animation` 和 `hand_pos` |
| `pos_alter` | `{ "槽位id": [最小值, 最大值] }`，用于该槽位的位置滑条 |
| `allow_animation_zoom` | `true` 时，加速拉栓或换弹会同步加快动画 |
| `refit_point` | 枪械改装点数 |
| `limb_factor` | 四肢命中伤害倍率 |
| `enchantment_ability` | 枪械附魔能力值 |
| `custom_hud` | ApricityUI 页面 id，例如 `mypack:combat_hud` |

`dual_wield.hand_pos` 的 `on_left` 与 `on_right` 可设置 `pos`、`mirror`、`offset`，用于指定第一人称手臂定位组及偏移。`movement_animation` 支持 `default_1`、`default_2`、`custom`。

Gunsmith Lib 枪盾的 `shield` 扩展有专用结构，写在 `gunsmithlib_extension.shield.taczfixes` 下，不属于常规 `taczfixes.shield` 字段。

## 自定义配件槽位

枪械 `taczfixes.attachment_slots` 定义该枪上的额外槽位。每个槽位 id 必须是 TaCZ 模型中可定位的槽位组名，并且不能与 TaCZ 原生槽位 id 冲突。模型通常需要相应的 `<id>_pos`、`<id>_adapter` 或 `<id>_default` 组。

```json
"attachment_slots": {
  "hidden_unavailable": true,
  "hidden_unavailable_default": false,
  "laser2": {
    "type": "laser",
    "allow_attachments": ["#tacz:laser", "tacz:laser_compact"],
    "dependence": { "scope": true },
    "conflict": { "handguard": ["#tacz:handguard"] },
    "builtin_attachments": {
      "attachments": ["mypack:laser_a", "mypack:laser_b"],
      "default_attached": "mypack:laser_a"
    }
  },
  "handguard": {
    "type": "custom",
    "name": "mypack.slot.handguard",
    "slot": "mypack:slot/handguard",
    "allow_attachments": ["#tacz:handguard"],
    "blacklist": ["mypack:forbidden_attachment"],
    "whitelist": ["mypack:compatible_attachment"],
    "pos_alter": [-1.0, 1.0]
  }
}
```

`type` 支持 `laser`、`grip`、`muzzle`、`stock`、`scope` 和 `custom`。原生类型沿用 TaCZ 的槽位名称、图标与类型规则。`custom` 槽位用 `name` 指定本地化键，用 `slot` 指定图标资源。

`allow_attachments`、`blacklist` 和 `whitelist` 支持配件 id 与 `#标签`。白名单可放宽正常的类型或槽位限制，黑名单优先级最高。`dependence` 指定启用条件，布尔值 `true` 表示对应槽有配件即可，数组可指定需要匹配的配件或标签。`conflict` 指定冲突槽位及配件条件。`builtin_attachments` 中的配件可直接在改装界面选择，不要求放入背包。

`hidden_unavailable` 控制未满足启用条件的自定义槽是否隐藏。`hidden_unavailable_default` 控制未开放的 TaCZ 原生槽位是否隐藏，未填写时沿用配置页设置。槽位的 `pos_alter` 是位置滑条范围。枪械级 `taczfixes.pos_alter` 也可用槽位 id 对应范围。

允许配件的标签文件放在 `data/<namespace>/tacz_tags/attachments/allow_attachments/<标签>.json`，内容为配件 id 数组。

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

`modifier` 内的属性 id 与 TaCZ 原生配件 modifier 相同，也会进入改装界面的属性比较。请只填写该适配器确实要调整的属性。

瞄具／握把槽位可用 `offset` 调整瞄准视角位置。旧的 `angle` 字段已不再用于旋转瞄具，瞄具朝向应由模型挂载节点本身决定。

## 配件 data 扩展

配件 data 放在 `data/<namespace>/data/attachments/<配件>.json`。下列字段写在其 `taczfixes` 对象中。

### 数值修饰器

除专门说明的字段外，数值调整使用 TaCZ Modifier 对象。常用成员有 `addend`、`percent`、`multiplier` 和 `function`。

```json
"fire_noise": {
  "addend": 2,
  "multiplier": 0.8
}
```

| 配件字段 | 调整对象 |
| --- | --- |
| `fire_noise` | 每发开火噪音 |
| `bullet_penetration` | 方块穿透倍率 |
| `pierce_damage_reduction` | 穿透伤害衰减比例 |
| `limb_factor` | 四肢伤害倍率 |
| `fire_knockback_power` | 开火击退力度 |
| `recoil_multiplier` | 后坐力倍率，按开火模式与连射序号设置 |
| `inaccuracy_multiplier` | 连射惩罚的最大堆叠、每发增量、回复速度和延迟 |
| `jump_inaccuracy` | 滞空散布倍率与变化速度 |
| `aiming_stamina` | 瞄准耐力相关倍率和参数 |
| `stamina` | 耐力消耗与恢复倍率 |
| `cooldown_speed`、`cooldown_delay` | 散布回正速度和延迟 |
| `friction`、`gravity`、`bullet_life` | 子弹摩擦、重力和存活时间 |
| `manual_action_time`、`reload_time`、`sprint_time` | 拉栓、换弹和疾跑时间 |
| `ammo_amount` | 弹容量 |
| `light` | 动态光照的持续时间和等级增量 |

安装的配件会调整其所属枪械。`fire_noise`、`bullet_penetration` 和 `pierce_damage_reduction` 会显示属性提示。开火噪音降低、方块穿透增加会以有利方向显示。

### 配件提供额外槽位

配件也可以在 `taczfixes.attachment_slots` 下为所装枪械追加槽位。槽位定义规则与枪械 data 类似，但**配件提供的槽位不支持** `dependence`、`conflict`、`hidden_unavailable` 和 `hidden_unavailable_default`。可在槽位定义里指定 `pos_alter` 范围。

### 配件开火模式与动态光

```json
"taczfixes": {
  "refit_point_consume": 10,
  "fire_mode_enable": ["auto"],
  "fire_mode_disable": ["semi"],
  "light": {
    "fire": { "time": 50, "level_max": 1, "level_min": 0 },
    "bullet": { "time": 0, "level_max": -1, "level_min": 0 }
  }
}
```

配件的 `light` 只调整 `time`、`level_max` 和 `level_min`，不修改颜色。配件中 `recoil_multiplier` 的模式结构与枪械 data 一致。

## 配件 display 扩展

配件 display 文件位于 `assets/<namespace>/display/attachments/<配件>.json`。本模组字段与 TaCZ 原生 display 字段并列。

| 字段 | 作用 |
| --- | --- |
| `group_offset` | 按模型组调整挂载位置，数组单位为 1/16 格 |
| `stepless` | 启用无级变倍，包含 `enable`、`zoom_min`、`zoom_max`、`speed`、`zoom_default` |
| `aiming_blur` | 配置开镜模糊，包括 `aim_blur_enabled`、`aim_blur_range`、`aim_blur_strength`、`aim_blur_far_distance`、`aim_blur_min_factor` |
| `taczfixes` | 绑定配件动画与 Lua 状态机 |

`stepless.enable` 启用后替代该瞄具的 TaCZ 离散倍率切换。`group_offset` 的偏移按模型组名称匹配，例如 `scope`、`laser` 或具体的定位组。

## 配件动画与 Lua 状态机

在配件 display 内增加 `taczfixes` 块，动画和状态机资源使用资源 id。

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

## 枪械 Lua 逻辑机

在枪械 data 使用 TaCZ 原生字段 `script` 指向 `assets/<namespace>/scripts/<脚本>.lua`，可用 `script_param` 传入参数。逻辑机可实现 TaCZ 原生入口：

| 入口 | 调用时机 |
| --- | --- |
| `M.shoot(api)` | 每次开火 |
| `M.start_reload(api)`、`M.tick_reload(api)`、`M.interrupt_reload(api)` | 换弹开始、换弹期间和换弹打断 |
| `M.start_bolt(api)`、`M.tick_bolt(api)` | 拉栓开始和拉栓期间 |
| `M.tick_heat(api)` | 过热逻辑 tick |
| `M.unload_ammo(api)` | 卸弹 |
| `M.calcSpread(api)` | 计算散布 |
| `M.tick_bullet(api)` | 本模组扩展，每 tick 对该枪发射的每颗子弹调用，客户端与服务端都会调用 |

本模组为逻辑机 API 补充的主要接口如下。

| Lua 接口 | 说明 |
| --- | --- |
| `getMainhandGun()`、`getOffhandGun()` | 主手与副手枪械 id |
| `getLevel()`、`getExp()`、`setExp(v)` | 枪械等级和经验 |
| `getDurability()`、`getDurabilityMax()`、`setDurability(v)` | 枪械耐久 |
| `getChargePower()`、`getChargePowerMax()`、`setChargePower(v)` | 枪械电量 |
| `getEnchantments()` | 枪械附魔列表 |
| `setRecoilMultiplier(v)` | 设置此枪下一发的后坐力倍率 |
| `getScoreboardValue(name)`、`runCommand(command)` | 获取开火者计分板值、以开火者身份运行命令（服务端） |
| `getPlayerFacing()`、`getPlayerTarget()`、`getPlayerPosition()`、`getInput()` | 获取玩家朝向、视线目标、位置和输入状态 |
| `getDualWieldState()` | 返回 `right`、`left` 或 `none` |
| `getScriptParams()` | 获取枪械 data 的 `script_param` |
| `tfGetCustomAttachment(slotId)`、`getAttachment(type)` | 获取自定义槽或 TaCZ 原生槽配件 id |
| `textShow(value, name)` | 替换语言字符串中的 `%name%` 占位符 |
| `setHudParam(key, value)`、`setHudParams(table)`、`clearHudParams()` | 设置 HTML HUD 自定义参数 |
| `replaceData(dataId)`、`replaceDisplay(displayId)` | 运行时替换此枪 data 或 display，成功时返回 `true` |

子弹 API 还提供 `getTickSinceSpawn()`、`getBulletFacing()`、`getBulletCoordinates()`、`getBulletMotion()`、`setBulletMotion(list)`、`removeThisBullet()`、`getPlayerFacing()`、`getPlayerTarget()`、`getPlayerPosition()` 和 `getInput()`。

示例可参考 [`example_logic.lua`](../example/example_logic.lua)。

## 自定义 HTML HUD

自定义 HUD 需要安装 ApricityUI。HTML 文件放在 `assets/<namespace>/hud/<页面>.html`，枪械 data 使用 `custom_hud` 指向页面，例如 `mypack:combat_hud` 或 `mypack:hud/combat_hud.html`。没有 ApricityUI 或页面不可用时显示 TaCZ 原生 HUD。

页面使用 Minecraft GUI 坐标系时，在 head 中加入：

```html
<meta name="aui-viewport" content="mode=gui">
```

本模组会写入 `body` 的 `data-taczfixes-*` 属性，并更新部分约定 id 的文本和 data 属性。

| body 属性 | 内容 |
| --- | --- |
| `data-taczfixes`、`data-taczfixes-gun` | HUD 已激活状态、枪械 id |
| `data-taczfixes-ammo`、`-ammo-max`、`-ammo-percent`、`-ammo-empty`、`-ammo-style` | 弹药数、弹药上限、弹药比例、空仓状态和弹药显示类型 |
| `data-taczfixes-heat`、`-heat-percent`、`-heat-locked`、`-has-heat` | 枪管热量和过热状态 |
| `data-taczfixes-fire-mode` | 当前开火模式 id |
| `data-taczfixes-aiming`、`-aim-progress` | 瞄准状态和瞄准进度（0 到 100） |
| `data-taczfixes-reloading`、`-offhand-reloading` | 主手和副手换弹状态 |
| `data-taczfixes-sprinting`、`-hold-breath`、`-dual-wield`、`-crawling`、`-sneaking`、`-show-crosshair` | 移动、屏息、双持、姿势和准星状态 |

常用元素 id 包括 `ammo-mag`、`ammo-inventory`、`ammo-type`、`ammo-type-icon`、`fire-mode`、`fire-mode-icon`、`gun-hud`、`heat-bar`、`heat-fill`、`heat-text`、`status-*` 和 `crosshair`。Lua 设置的自定义 HUD 参数可用 `data-taczfixes-bind="参数名"` 显示文本，用 `data-taczfixes-bind-width="参数名"` 设置百分比宽度。

页面示例见 [`example_custom_hud.html`](../example/example_custom_hud.html)。

## PBR 材质与动态迷彩

### 枪械 PBR 材质

模型底色贴图可配同名 `_s.png` 和 `_n.png`。例如 `rifle.png` 的贴图为 `rifle_s.png` 和 `rifle_n.png`。`_s` 贴图用于粗糙度、金属度／反射和自发光信息，`_n` 贴图用于法线细节。若枪械材质没有 `_s` 贴图，可在枪械 data 中设置 `pbr_material` 作为该枪的材质兜底。

```json
"pbr_material": {
  "roughness": 0.45,
  "metalness": 0.55,
  "reflection": 0.35,
  "anisotropy": 0.5
}
```

| 参数 | 范围 |
| --- | --- |
| `roughness` | 0.045 到 1 |
| `metalness` | 0 到 1 |
| `reflection` | 0 到 4 |
| `anisotropy` | 0 到 1 |

单独提供的 `_s`、`_n` 贴图优先用于对应材质区域。缺省材质参数使用配置页的全局 PBR 值。

### 动态迷彩

迷彩声明放在 `data/<namespace>/camo/<名称>.json`，着色器放在 `assets/<namespace>/camo/<名称>.glsl`。

```json
{
  "name": "mypack.camo.violet",
  "shader": "mypack:camo/violet",
  "strength": 0.9,
  "emissive": 0.2,
  "params": [[0.8, 1.0, 0.0, 0.0]]
}
```

着色器需要实现下列函数：

```glsl
vec4 taczfixesCamo(vec2 uv, float time, vec4 p0, vec4 p1, vec4 p2) {
    return vec4(1.0, 0.4, 0.1, 0.8);
}
```

`uv` 是枪械贴图坐标，`time` 是秒，`p0`、`p1`、`p2` 来自 `params`，最多可提供三个 `vec4`。返回值的 RGB 是迷彩颜色，A 是混合强度。着色器片段中不要声明 `#version`、`main`、`uniform` 或 sampler。所有枪包迷彩片段会合并到同一个 shader，因此自定义函数名必须全局唯一，辅助函数也应加独特前缀。

完整示例见 [`camo_example_pack`](../example/camo_example_pack/README.md)。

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