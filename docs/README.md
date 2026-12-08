# MioKit 用户手册

## 第一次使用，从这里开始

先用 MioKit 打开记事本，再加一个自己的文件夹，试着从搜索结果里复制它的路径。整个练习只用搜索框和 Windows 自带的程序。

**[第一次搜索：打开记事本](guide/search.md#第一次搜索打开记事本)**

刚装好 MioKit，先[完成首次启动](user-guide.md#首次启动)。按快捷键没反应，可以[核对搜索框的呼出按键](guide/search.md#呼出选择和返回)。

找到文件夹后，如果只想让它出现在空搜索框里，试试[固定到搜索首页](guide/actions.md#把常用节点固定到首页或设快捷键)。想把它和同一项目的应用、文档归到一起，去[启动窗建一个分类](guide/launcher.md#把刚找到的文件夹放进启动窗)。

## 按需要查阅

### 面向用户

- [功能介绍](features.md)：了解 MioKit 的能力和适用场景。
- [详细功能资料](product/README.md)：查某个功能支持什么、设置项有什么作用。
- [用户指南](user-guide.md)：安装、快速开始和常见问题的入口。

### 功能使用教程

**搜索与启动。** 从[第一次搜索](guide/search.md#第一次搜索打开记事本)开始。要取地址，试[复制路径](guide/search.md#复制文件夹的路径)；要一起打开文档和目录，建一个[启动组合](guide/quick-launch.md#创建启动组合)。喜欢把资料摆在一起、用哪项点哪项，就[建一个启动窗分类](guide/launcher.md#把刚找到的文件夹放进启动窗)。

**键盘和鼠标。** 只有一项天天用，可以[给它配一个快捷键](guide/actions.md#把常用节点固定到首页或设快捷键)。用鼠标时，想看文字再点，选[主面板](guide/main-panel.md#第一次配置)；想在指针旁挑方向，选[轮盘](guide/radial-menu.md#第一次配置)；能记住轨迹，再试[手势](guide/mouse-gestures.md#第一次配置)。已有入口可用[节点面板拖入](guide/drag-and-drop.md#用节点面板便捷拖拽)。

**自动化与 AI。** 托盘里有「脚本设置」时，可以[写一段 Lua 并从搜索运行](guide/lua-scripts.md)。需要同一台电脑上的客户端连接 MioKit，先[核对 MCP 服务和可用工具](guide/desktop-host-mcp.md)。

**插件与结果操作。** [安装表达式计算](guide/plugins.md#安装表达式计算)后试算一道题；要看插件如何给搜索结果添加操作，试着[把一个待办任务组放在桌面](guide/plugin-workflows.md#待办清单把一个任务组留在桌面)。

**外观与布局。** 想改窗口明暗、色板或背景模糊，去[外观设置](guide/appearance.md)。想改变一屏容纳的操作数量，去[主面板布局](guide/main-panel.md#调整布局与呼出行为)或[轮盘圈层](guide/radial-menu.md#圈层和布局)。

想看几种入口怎么搭配，可以按[使用场景](guide/workflows.md)选一个例子。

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
