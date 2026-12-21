# delivery_adventure

2D 像素风叙事小游戏《你看到那只长着天使翅膀的猫咪了吗》（暂名），Unreal Engine 5.9 C++ 项目。

## 环境要求

- Unreal Engine 5.9
- Visual Studio 2022（含“使用 C++ 的游戏开发”工作负载）

## 插件

| 插件 | 来源 | 说明 |
| --- | --- | --- |
| Paper2D | 引擎自带 | 默认启用，无需额外操作 |
| PaperZD 2.2.5 | [Fab：PaperZD](https://www.fab.com/listings/6664e3b5-e376-47aa-a0dd-f7bbbd5b93c0)（Critical Failure Studio，免费） | 2D 动画状态机，安装在 `Plugins/Marketplace/PaperZD` |

### 从 Fab 安装 PaperZD

仓库里只提交了 PaperZD 的源码、`.uplugin`、配置和内容，编译产物（`Binaries/`、`Intermediate/`）已被 `.gitignore` 排除。克隆后二选一：

1. **从 Fab 安装（推荐）**：在编辑器中打开 Fab 面板，搜索 PaperZD，选择 UE 5.9 版本加入项目，按提示重启编辑器。
2. **从源码编译**：右键 `delivery_adventure.uproject` → Generate Visual Studio project files，然后用 Visual Studio 编译 `Development Editor`，PaperZD 会随项目一起编译。

PaperZD 的授权遵循 Fab 上的 Personal / Professional 许可，以 Fab 页面为准。
