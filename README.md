<a name="miokit"></a>
<h1 align="center">MioKit</h1>

<p align="center"><strong>在 Windows 上用键盘找应用和项目目录，用鼠标调用常用动作。</strong></p>

<p align="center">
  <strong><a href="https://apps.microsoft.com/detail/9n64fzj6nsk3">从 Microsoft Store 安装</a></strong> ·
  <a href="docs/README.md">用户手册</a> ·
  <a href="https://www.tinyisle.cn/">官方网站</a>
</p>

<p align="center">
  <a href="docs/guide/search.md"><img src="assets/images/readme/search-home-dark.webp" width="100%" alt="完整的 MioKit 深色毛玻璃搜索窗。未输入关键词，固定节点和最近使用显示不同的演示项目。"></a>
</p>

<p align="center"><em>打开搜索框就能看到固定节点和最近使用。Windows 开发版整窗实拍，使用演示数据。</em></p>

<a name="为什么使用-miokit"></a>
<a name="可以怎样用"></a>

## 一个项目目录，只收录一次

1. **收录并找到它。** 把「项目目录」加入[自定义启动](docs/guide/quick-launch.md#添加文件或文件夹)。以后按 `Alt + Space` 输入目录名，找到已收录的那一项。
2. **决定这一次要做什么。** 选中结果按 `Enter` 打开目录。如果只要它的路径，则单按 `Alt`，选 **复制路径**，再把路径粘贴到需要的位置。
3. **给常用目录留个入口。** 把同一个目录节点拖进启动窗的「日常工作」分类，或者绑定到主面板的格子、轮盘的扇区或一条鼠标手势。下次用顺手的入口打开它，不必重新添加目录。

复用的是**目录节点**。在搜索菜单临时选过的 **复制路径** 是针对这条结果的附加操作，不会跟着节点变成其他入口的默认动作。[节点与 Action](docs/guide/actions.md)

## 功能一览

<a name="搜索结果与快捷操作"></a>
<a name="几个键找到并打开"></a>
<a name="自定义启动为常用工作环境设置入口"></a>

### 用键盘找到下一步

- [**搜索框**](docs/guide/search.md)支持按名称、拼音和别名找已收录的应用、系统入口及节点。用 `/` 查看当前可进入的插件搜索范围。
- [**结果操作**](docs/guide/actions.md#在搜索结果上使用-action)随选中的结果变化。支持时可复制路径、固定到首页、管理别名或为节点录入全局快捷键。
- [**快速启动库**](docs/guide/quick-launch.md)可以添加自定义文件和目录，也能把编辑器、项目目录与几份文档排进一个启动组合。

<a name="启动窗按项目和用途收纳"></a>
<a name="给每个项目一个地方"></a>
<a name="便捷拖拽找到一次放到需要的位置"></a>

### 按项目摆好应用和资料

用[**启动窗**](docs/guide/launcher.md)把应用、文件夹和文档放到同一个分类。要加入已收录的节点，可从[**节点面板**](docs/guide/drag-and-drop.md)拖入。要加入尚未收录的文件或目录，也可直接从资源管理器拖入并确认。

<p align="center">
  <a href="docs/guide/launcher.md"><img src="assets/images/readme/launcher-dark.webp" width="100%" alt="完整的深色毛玻璃启动窗。左侧是分类，日常工作分类中有项目目录、会议纪要和常用应用。"></a>
</p>

<p align="center"><em>「日常工作」分类。项目资料和常用应用放在一起。</em></p>

<a name="主面板跟随当前软件切换动作"></a>
<a name="把动作放到鼠标旁"></a>
<a name="轮盘在鼠标周围选择动作"></a>
<a name="鼠标手势把熟悉的动作绑定到轨迹"></a>

### 鼠标不离开当前应用

- [**主面板**](docs/guide/main-panel.md)上方放所有应用共用的节点，下方跟随当前应用。比如在浏览器里显示发布清单，切到其他软件时仍保留上方的常用入口。
- [**轮盘**](docs/guide/radial-menu.md)默认按住右键拖出。指向已经绑定的扇区再松开，比如在指针旁打开项目目录。
- [**鼠标手势**](docs/guide/mouse-gestures.md)默认按住侧键 X1 绘制。给「上」绑定项目目录后，不用打开菜单也能直接调用它。

<p align="center">
  <a href="docs/guide/main-panel.md"><img src="assets/images/readme/main-panel-dark.webp" width="300" alt="完整的深色毛玻璃主面板。上方是常用区，下方是 Microsoft Edge 对应的发布页，底部显示当前应用。"></a>
</p>

<p align="center"><em>主面板示例。上方是「常用」，下方是 Microsoft Edge 的「发布」页。</em></p>

<a name="插件扩展"></a>
<a name="设置与个性化"></a>

### 按需添加工具、调整外观

- [**插件**](docs/guide/plugins.md)可以加入新搜索结果、可执行节点和附加操作。想试现成例子，可从[快速输入与待办清单](docs/guide/plugin-workflows.md)入手，也可以[浏览插件](https://www.tinyisle.cn/plugins)。
- [**外观与毛玻璃**](docs/guide/appearance.md)可分别设置明暗模式、主题色板和窗口背景模糊。系统不支持模糊时，界面会使用普通背景。

## 快速开始

<a name="默认呼出方式"></a>

1. 从 [Microsoft Store](https://apps.microsoft.com/detail/9n64fzj6nsk3) 安装 MioKit，按提示完成[首次启动](docs/user-guide.md#首次启动)。
2. 按 `Alt + Space` 搜索「记事本」，选中结果按 `Enter` 打开。
3. 按 `Ctrl + Space` 打开启动窗，或按鼠标中键打开主面板。先整理一个常用入口，再试需要提前绑定的轮盘和手势。已改过按键时，以本机配置为准。

想照着一个场景搭配几个入口，可看[使用场景](docs/guide/workflows.md)。

## 文档

[用户手册](docs/README.md) · [功能索引](docs/features.md) · [产品功能资料](docs/product/README.md)

### 开发预览

仅适用于已显示对应入口的 MioKit 构建，当前商店可用性和最低支持补丁尚未确认。安装 CodeAgent 不会提供这些桌面功能。[版本说明](docs/README.md#开发预览)

- [**Lua 脚本**](docs/guide/lua-scripts.md) · 把本地脚本保存为节点，从搜索运行，或绑定到其他入口。
- [**桌面宿主 MCP**](docs/guide/desktop-host-mcp.md) · 用同一台 Windows 上的客户端连接 MioKit、检查工具发现，并在用完后关闭服务。

## 帮助与社区

[问题列表](https://github.com/tiny-isle/MioKit/issues) · [报告问题](https://github.com/tiny-isle/MioKit/issues/new?template=bug_report.md) · [提出建议](https://github.com/tiny-isle/MioKit/issues/new?template=feature_request.md) · [贡献指南](docs/contributing.md) · [插件开发 CodeAgent](https://github.com/tiny-isle/MioKit.CodeAgent)
