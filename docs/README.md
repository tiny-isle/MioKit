# MioKit 用户手册

## 第一次使用，从这里开始

还没见到搜索框？先[安装 MioKit，完成首次设置](user-guide.md#安装)。已经在任务栏右下角看到 MioKit 图标，就可以开始了。

1. [打开记事本](guide/search.md#第一次搜索打开记事本)。按 `Alt + Space`，输入「记事本」，按回车。
2. [加一个自己的文件夹](guide/search.md#找到同一个文件夹)。给它起名「示例工作区」，以后搜这个名字就能打开。
3. [复制文件夹路径](guide/search.md#复制文件夹的路径)。把地址粘贴到刚才打开的记事本里，看看是不是你选的文件夹。

这三步都不需要插件。按键没反应时，先[检查搜索框的快捷键](guide/search.md#呼出选择和返回)。

<a name="按需要查阅"></a><a name="面向用户"></a>

## 功能使用教程

| 我想做什么 | 跟着做 |
| --- | --- |
| 少打几个字就找到文件夹 | [用拼音或别名搜索](guide/search.md#用拼音或别名找回这个文件夹) · [固定到首页或设快捷键](guide/actions.md#把常用节点固定到首页或设快捷键) |
| 整理一个项目的应用和资料 | [放在同一页，自己点选](guide/launcher.md#把刚找到的文件夹放进启动窗) · [一次打开好几项](guide/quick-launch.md#创建启动组合) |
| 把文件或已有的工具放进面板 | [从资源管理器拖文件](guide/drag-and-drop.md#从资源管理器拖入本地内容) · [从节点面板拖已有项目](guide/drag-and-drop.md#用节点面板便捷拖拽) |
| 在鼠标旁打开常用工具 | [中键打开主面板](guide/main-panel.md#第一次配置) · [在轮盘上挑方向](guide/radial-menu.md#第一次配置) · [画手势](guide/mouse-gestures.md#第一次配置) |
| 用插件省去重复操作 | [在搜索框算数](guide/plugins.md#安装表达式计算) · [输入常用回复](guide/plugin-workflows.md#快速输入把一句话送进空白编辑器) · [把待办放在桌面上](guide/plugin-workflows.md#待办清单把一个任务组留在桌面) |
| 改外观或一屏显示的内容 | [明暗、主题色和毛玻璃](guide/appearance.md) · [主面板格子](guide/main-panel.md#调整布局与呼出行为) · [轮盘圈数](guide/radial-menu.md#圈层和布局) |

想看几个功能怎么搭配？[跟着两段动图打开项目和会议议程](guide/workflows.md#开会前打开项目和议程)，或[挑一个自己的日常场景](guide/workflows.md)。

<a name="开发预览"></a>

### 自动化与 AI

- [用 Lua 脚本弹出一条通知](guide/lua-scripts.md#新建并保存脚本)。右键单击托盘里的 MioKit 图标，进入 **脚本设置** 新建脚本，保存后从搜索框运行。
- [用 MCP 连接本机 AI 客户端](guide/desktop-host-mcp.md)。在 **基础设置 → AI 设置** 里启用 MCP 服务，复制地址，在客户端里添加连接并查看工具列表。

## 遇到问题时

| 我遇到的情况 | 先查这里 |
| --- | --- |
| 快捷键没反应，或搜不到应用、文件 | [常见问题](user-guide.md#常见问题) |
| 按 `Alt` 没有弹出操作菜单 | [看右下角有没有提示](guide/search.md#单按-alt-没反应时先看当前画面) |
| 不知道该选全局、通用还是某个软件 | [各自影响哪些位置](guide/actions.md#全局通用与应用专属) |
| 改完设置没生效 | [哪些地方需要手动保存](guide/actions.md#哪些操作需要保存) |
| 拖进去没反应 | [看拖的是什么、放在哪里](guide/drag-and-drop.md#拖不进去时) |
| 文件搬家了，原来的图标打不开 | [改一次路径，保留其他地方的图标](product/workflows.md#场景九文件搬家后修正入口) |
| 装好插件却找不到它 | [检查插件提供了哪些用法](guide/plugins.md#为什么搜索和节点面板不一样) |
| 开了毛玻璃，背景没变化 | [检查系统与窗口支持情况](guide/appearance.md#开了仍是普通背景怎么办) |

知道功能叫什么，可以查[功能索引](features.md)。想了解某个设置具体影响哪里，查[功能详解](product/README.md)。安装、更新和卸载见[用户指南](user-guide.md)。

## 反馈与文档贡献

[报告问题](https://github.com/tiny-isle/MioKit/issues/new?template=bug_report.md)时，请写明 MioKit 版本、当时使用的软件、按了什么和看到的结果。截图前请遮住私人信息。

[提出建议](https://github.com/tiny-isle/MioKit/issues/new?template=feature_request.md) · [贡献指南](contributing.md) · [开源致谢](acknowledgements.md)

## 阅读与版本说明

教程里的文件名、分类和已固定的图标都是示例。部分截图取自 Windows 开发版，旧版按钮名称可能不同。可在设置中心的 **关于** 查看自己的版本。

[返回项目首页](../README.md)
