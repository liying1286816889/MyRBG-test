# 2D 横版动作 RPG（单机原版）

一个用 Unity 做的 **2D 横版动作角色扮演游戏**课程项目：带完整技能系统、多类型敌人的状态机 AI、背包与存档。

> 这个项目后来被改造成了联机版 —— 见 **[MultiplayerOurRBG](../MultiplayerOurRBG)**（专用服务端 + 最多 4 人）。

| 项目 | 说明 |
|---|---|
| 引擎 | Unity 2022.3.56f1c1（中国版） |
| 渲染 | 2D · Tilemap · Cinemachine |
| 异步与表现 | UniTask · DOTween · Addressables |
| 脚本规模 | 138 个 C# 脚本 |
| 平台 | Windows |

---

## 一、玩法

横版视角推进关卡，一路清理杂兵，用**技能 + 普攻**对付弓箭手、骷髅和死神。

| 操作 | 说明 |
|---|---|
| `A` `D` / `方向键` | 移动 |
| `Space` | 跳跃 |
| `鼠标左键` | 普通攻击 |
| `Q` `W` `E` `R` | 释放技能 |
| `Esc` | 暂停 |

---

## 二、系统构成

### 技能

每个技能都是独立的 `*_Skill_Controller`，统一由 `SkillManager` 调度，冷却与消耗走同一套接口：

| 技能 | 表现 |
|---|---|
| 黑洞 `Blackhole` | 聚怪 + 持续伤害，带快捷键版本 |
| 影分身 `Clone` | 生成可攻击的分身 |
| 水晶 `Crystal` | 范围爆发 |
| 飞剑 `Sword` | 投掷穿透 |
| 冰火 `IceAndFire` | 双属性范围技 |
| 震荡 / 雷霆 `ShockStrike` / `ThunderStrike` | 落点范围伤害 |
| 死神法术 `DeathBringerSpell` | Boss 同款技能 |

### 敌人 AI

三种敌人各有一套**独立的状态机**，状态按 `Idle / Move / Battle / Attack / Stunned / Dead` 拆分，每个状态一个类：

- **弓箭手 `Archer`** —— 远程，会保持距离射击
- **骷髅 `Skeleton`** —— 近战追击
- **死神 `DeathBringer`** —— 精英 / Boss，多段技能

状态切换由 `EnemyStateMachine` 统一驱动，动画事件通过 `Enemy_AnimationTriggers` 回传，避免动画和逻辑耦合。

### 其它系统

| 模块 | 说明 |
|---|---|
| `Items and Inventory` | 物品定义与背包，支持堆叠与使用 |
| `Stats` | 角色属性（血量 / 伤害 / 防御等），数值走数据类而不是硬编码 |
| `SaveAndLoad` | 存档读写，支持断点续玩 |
| `Effects` | `AfterImageFX` 残影、`PlayerFX`、`EntityFX`、飘字等表现层 |
| `Manager` | 关卡、音效区域（`AreaSound`）、检查点（`CheckPiont`） |
| `Parallaxbackground` | 多层视差背景 |

---

## 三、实现上值得一提的几点

**状态机而不是 switch**
敌人行为全部拆成状态类，新增一种行为只需要加一个状态类，不用在 `Update` 里堆 `if`。缺点是对初学者来说类数量看着多，好处是三个月后回来还能看懂。

**动画与逻辑解耦**
动画不直接改数值，只在关键帧上通过 Animation Event 调用 `Enemy_AnimationTriggers` 的方法，逻辑层决定发生什么。这样换动画资源不会破坏战斗逻辑。

**异步与表现分离**
资源加载走 Addressables + UniTask（`await` 而不是协程嵌套），表现层（位移、缩放、颜色）走 DOTween。战斗逻辑本身不关心这两者。

**视差背景**
`Parallaxbackground` 按摄像机位移对不同层做不同比例的偏移，产生纵深。

---

## 四、目录结构

```
Assets/
├── Scripts/
│   ├── Player/                 玩家控制与输入
│   ├── Enemy/                  敌人基类、状态基类、三种敌人的状态实现
│   ├── Skill_Controllers/      各技能的具体实现
│   ├── Skills/                 技能基类与管理器
│   ├── Stats/                  属性与数值
│   ├── Items and Inventory/    物品与背包
│   ├── SaveAndLoad/            存档
│   ├── Effects/                特效、残影、飘字
│   ├── Manager/                关卡、音效、检查点
│   └── UI/                     界面
├── Animator/                   动画控制器与动画片段
├── Prefabs/                    预制体
├── Data/                       ScriptableObject 数据
├── Scenes/                     Main Menu · MainScene · MainPass1
└── TilePalette/                瓦片调色板
```

---

## 五、运行

用 Unity `2022.3.56f1c1` 打开，`Scenes/Main Menu` 开始 Play 即可。首次打开会从 Addressables 组里构建资源，等它跑完。

---

## 六、说明

课程作业性质的个人作品，仅用于学习交流。美术 / 音效素材版权归原课程与原作者所有，请勿商用。
