# delivery_adventure 项目说明

请用中文和我交流。

## 我是谁

我叫 BK，在做游戏程序方向的求职作品集。C++ 是正常水平，这个项目要拿去面试，所以核心系统必须是我自己写的。

## 游戏是什么

2D 像素风叙事小游戏，暂名《你看到那只长着天使翅膀的猫咪了吗》。

主角是一个送外卖的年轻人。每天的循环是：梦境 → 闹钟响起床 → 出门送外卖（俯视角跑酷玩法：躲障碍、在路口选路、送达赚钱）→ 晚上回家 → 睡觉。

第一天晚上他捡到一只受伤的流浪小猫。之后每天醒来，小猫都变成更大的猫娘：5 岁、初中、毕业、50 岁。主角一直在为她攒钱（学费、首付），故事讲的是陪伴和时间流逝。

现在的目标：先把“第一天”从头到尾跑通（垂直切片）。

## 技术规格

- Unreal Engine 5.9，C++ 项目
- 2D 用 Paper2D，动画状态用 PaperZD 插件
- 内部分辨率 480×270，正交摄像机 Ortho Width = 480，1 像素 = 1 单位，输出 1920×1080（整数放大 4 倍）
- 像素图必须用最近点过滤、关闭 Mipmap（Apply Paper2D Texture Settings），精灵材质用 MaskedUnlitSpriteMaterial
- 关闭抗锯齿、自动曝光、动态模糊；后处理 Tone Curve Amount = 0
- 侧视场景：X 左右，Z 上下，Y 前后层级
- 角色尺寸：成年人 72×128，小孩 36×64，猫的动画帧 52×52

## 素材

所有处理好的素材在 `D:\Desgined_Game\Delivery_adventure_art_assets\Processed`，里面的 README.md 有说明：

- backgrounds/：卧室白天、夜晚、冷清版；梦境三层视差（夜空、城市、loop 版本可无缝循环）
- sprites/characters/：主角和猫娘各阶段的小人，猫
- sprites/props/：道具（闹钟、纸箱、门、电线杆、红烧肉等），her_ 开头的是猫娘住在家里时的小物件
- sprites/runner/：送外卖玩法用（骑车主角、行人、金币、路口方向牌）
- animations/：猫走路、长翅膀、飞行的精灵表，每帧 52×52
- portraits/：对话立绘（精细插画风，不要用像素过滤）
- expressions/：表情头像，命名 face_角色_表情.png，表情有 neutral、happy、sad、surprised、closed
- 道路地块和汽车用 Raw/kenney_roguelike-modern-city，UI 用 Raw/kenney_ui-pack（CC0 授权）

导入到 Content 后的目录：Art/Backgrounds、Art/Sprites、Art/Animations、Art/Portraits、Art/Expressions、Art/UI、Audio、Blueprints、Data。

## 分工（很重要）

**这些由我自己用 C++ 写，你不要替我写实现：**
主角移动、交互系统（IInteractable）、对话系统逻辑（FDialogueLine 和显示逻辑）、一天的流程管理（GameInstance 子系统）、视差滚动、猫的动画状态机、梦境流程、道路无限生成、骑车操作、碰撞反馈、路口选路和送达、晚上捡猫回家的流程。

这些部分你可以：解释概念、帮我理思路、审我写的代码、帮我查 bug。我明确要你写某段代码时再写。

**这些可以交给你直接做：**
启用插件、导入素材和设置像素过滤、切 Flipbook、摆关卡里的背景和道具、拼 TileSet 和 TileMap、UMG 界面的布局（只做布局，逻辑我来接）、往数据表里录台词、基于我写的 C++ 基类做蓝图子类、在 Fab 找素材和音效、跑游戏查日志。

## 工作规则

- 动手改项目之前，先提醒我用 Git 提交一次
- 删除或覆盖已有资产之前，先问我
- 改完关卡或界面，截一张视口截图给我看
- 每次做完说清楚改了哪些资产、放在哪里
- 用到 Fab 素材时，告诉我它的授权

## 当前进度

- 已完成：新建 C++ 项目、初始化 Git、连上 Unreal MCP 和 Unreal Assistant
- 下一步：启用 Paper2D 并加入 PaperZD → 建文件夹并导入素材 → 像素画面设置 → 切 Flipbook → 摆卧室场景
