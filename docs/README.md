# MioKit 用户手册

这里集中介绍 MioKit 的功能、使用方法与常见问题，也提供问题反馈和功能建议入口。

## 第一次使用，从这里开始

1. 先阅读[安装与快速开始](user-guide.md)，再用[搜索框教程](guide/search.md)搜应用或自定义文件夹。
2. 选择一个常用文件夹，按[启动窗教程](guide/launcher.md)创建分类并拖入，试着点击打开。
3. 想用结果的附加操作，或将同一节点放到其他入口，阅读[节点与 Action](guide/actions.md)。
4. 想整理一整套工作入口时，参考[使用场景](guide/workflows.md)，把示例中的节点替换成自己的内容。

搜索框默认 `Alt + Space`，启动窗默认 `Ctrl + Space`，主面板默认鼠标中键。轮盘和手势需要先设置布局或绑定，详见各自教程；已改过按键时以本机配置为准。

## 按需要查阅

### 面向用户

- [功能介绍](features.md)：了解 MioKit 的能力和适用场景。
- [详细功能资料](product/README.md)：独立整理的产品功能正文、配置项与完整场景，也可用于搭建网站。
- [用户指南](user-guide.md)：安装、快速开始和常见问题的入口。

### 功能使用教程

| 教程 | 内容 |
| --- | --- |
| [搜索框](guide/search.md) | 拼音与别名、首页、键盘交互、专用搜索范围 |
| [节点与 Action](guide/actions.md) | 默认与附加动作、节点复用、应用专属配置、保存与撤销 |
| [启动窗](guide/launcher.md) | 分类收纳、节点和文件拖入、图标整理、窗口设置 |
| [主面板](guide/main-panel.md) | 全局与应用区、动作页、中键组合、格子布局 |
| [轮盘](guide/radial-menu.md) | 按住拖动触发、扇区绑定、多圈布局、子轮盘 |
| [鼠标手势](guide/mouse-gestures.md) | 轨迹绑定、停顿候选、修饰键、自定义录制、识别测试 |
| [拖拽与节点面板](guide/drag-and-drop.md) | 节点来源与分类、拖放接收矩阵、重复与部分成功 |
| [快速启动库](guide/quick-launch.md) | 应用与系统扫描、自定义启动项和组合、扫描目录与过滤 |
| [插件管理和扩展](guide/plugins.md) | 安装来源、启停与更新、搜索和节点入口、附加操作的来源 |
| [插件使用示例](guide/plugin-workflows.md) | 在空白编辑器试快速输入，把待办任务组放到桌面 |
| [外观与毛玻璃](guide/appearance.md) | 明暗和色板、统一背景模糊、旧版入口和回退 |
| [使用场景](guide/workflows.md) | 项目开工、应用专属工具、关联程序、轮盘与手势分工 |

### 开发预览

仅当你的 MioKit 已显示对应入口时继续。最低支持补丁和 Microsoft Store 当前可用性尚未确认；安装 CodeAgent 不会提供这些桌面功能。没有入口时，请继续查阅上方的[功能使用教程](#功能使用教程)。

- [Lua 脚本（开发预览）](guide/lua-scripts.md) · 在 **脚本设置** 练习运行脚本、引用脚本库与读取共享变量。
- [桌面宿主 MCP（开发预览）](guide/desktop-host-mcp.md) · 从 **AI 设置** 启用本机服务、检查工具发现并关闭。

### 遇到问题时

| 问题 | 先查看 |
| --- | --- |
| 快捷键没反应、插件安装失败、搜不到内容 | [用户指南：常见问题](user-guide.md#常见问题) |
| 搜索结果按 Alt 没反应 | [检查当前搜索画面](guide/search.md#单按-alt-没反应时先看当前画面) |
| 不清楚全局、通用和应用专属的区别 | [节点与动作配置](guide/actions.md#全局通用与应用专属) |
| 修改后没生效、不知道是否需要保存 | [保存与撤销说明](guide/actions.md#哪些操作需要保存) |
| 文件或节点拖不进去 | [拖拽排查步骤](guide/drag-and-drop.md#拖不进去时) |
| 启动参数、组合或扫描结果不符合预期 | [快速启动](guide/quick-launch.md) |
| 插件已安装，找不到搜索结果或节点 | [检查插件提供的入口](guide/plugins.md#为什么搜索和节点面板不一样) |
| 打开毛玻璃后仍是普通背景 | [毛玻璃排查](guide/appearance.md#开了仍是普通背景怎么办) |

反馈问题时，请说明 MioKit 版本、操作入口、触发按钮、当前应用和复现步骤。相关模板与说明见[贡献指南](contributing.md)。

### 反馈与文档贡献

- [问题反馈](https://github.com/tiny-isle/MioKit/issues/new?template=bug_report.md)
- [功能建议](https://github.com/tiny-isle/MioKit/issues/new?template=feature_request.md)
- [贡献指南](contributing.md)
- [开源致谢](acknowledgements.md)

## 阅读与版本说明

用户教程按当前产品界面整理；安装版本较旧时，部分入口或选项可能尚未提供，请结合版本更新情况查看。教程中的具体节点名称以本机已启用的功能和插件为准。

返回：[项目首页](../README.md)
