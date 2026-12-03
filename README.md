<a name="miokit"></a>
<h1 align="center">MioKit</h1>

<p align="center"><strong>一处收录，处处调用。Windows 上的效率工作台。</strong></p>

<p align="center">
  <strong><a href="https://apps.microsoft.com/detail/9n64fzj6nsk3">从 Microsoft Store 安装</a></strong> ·
  <a href="docs/README.md">用户手册</a> ·
  <a href="https://www.tinyisle.cn/">官方网站</a>
</p>

<p align="center">
  <a href="docs/guide/search.md"><img src="assets/images/readme/search-home-dark.webp" width="100%" alt="深色毛玻璃搜索框的完整空搜索页，固定节点与最近使用显示不同的演示项目"></a>
</p>

<p align="center"><em>还没输入关键词，固定节点和最近使用已经在手边。Windows 开发版实拍，深色毛玻璃，使用演示数据。</em></p>

<a name="为什么使用-miokit"></a>

MioKit 把应用、文件夹、文档和插件功能整理成可复用的**节点**。一个项目目录只需收录一次。临时找它就从键盘搜索，想与其他项目资料放在一起就加入启动窗，习惯用鼠标时也可以把它绑定到主面板、轮盘或手势。

## 功能一览

<a name="搜索结果与快捷操作"></a>

### 几个键，找到并打开

用[搜索框](docs/guide/search.md)按名称、拼音或别名查找。选中结果按 `Enter` 执行默认动作，单按 `Alt` 查看这条结果能用的附加操作。常用项可以固定到首页，不必每次重新输入。想把编辑器、目录和几份资料一起打开，可以用[启动组合](docs/guide/quick-launch.md#创建启动组合)。

<a name="启动窗按项目和用途收纳"></a>
<a name="便捷拖拽找到一次放到需要的位置"></a>
<a name="自定义启动为常用工作环境设置入口"></a>

### 给每个项目一个地方

用[启动窗](docs/guide/launcher.md)按项目或用途分组，左侧选分类，右侧点开应用、文件夹或文档。用[节点面板](docs/guide/drag-and-drop.md)拖入已收录的节点，也可以从资源管理器拖入新的文件或目录。移除分类里的入口不会删除原件。

<p align="center">
  <a href="docs/guide/launcher.md"><img src="assets/images/readme/launcher-dark.webp" width="100%" alt="完整的深色毛玻璃启动窗，左侧展示分类，日常工作分类中有项目目录、会议纪要和常用应用"></a>
</p>

<p align="center"><em>「日常工作」把项目资料和常用应用放在同一分类。Windows 开发版整窗实拍。</em></p>

<a name="主面板跟随当前软件切换动作"></a>
<a name="轮盘在鼠标周围选择动作"></a>
<a name="鼠标手势把熟悉的动作绑定到轨迹"></a>

### 把动作放到鼠标旁

[主面板](docs/guide/main-panel.md)上方保留跨应用通用的入口，下方随当前软件切换。比如做发布准备时，把清单、编辑器和笔记放在浏览器对应的动作页，换到其他软件时继续保留上方的常用项。想在指针周围挑选动作可配置[轮盘](docs/guide/radial-menu.md)，熟悉后也可以用[鼠标手势](docs/guide/mouse-gestures.md)直接调用同一节点。

<p align="center">
  <a href="docs/guide/main-panel.md"><img src="assets/images/readme/main-panel-dark.webp" width="300" alt="完整的深色毛玻璃主面板，上方是常用区，下方是 Microsoft Edge 对应的发布页，底部显示当前应用"></a>
</p>

<p align="center"><em>上方是「常用」，下方是 Microsoft Edge 的「发布」页。Windows 开发版整窗实拍。</em></p>

## 快速开始

<a name="默认呼出方式"></a>
<a name="可以怎样用"></a>

1. 从 [Microsoft Store](https://apps.microsoft.com/detail/9n64fzj6nsk3) 安装，按提示完成[首次启动](docs/user-guide.md#首次启动)。
2. 默认按 `Alt + Space` 打开搜索框，输入「记事本」并按 `Enter`。再搜一次，单按 `Alt` 对照这条结果支持的其他动作。
3. 默认按 `Ctrl + Space` 打开启动窗，或按鼠标中键打开主面板。把一个常用项目目录放到最顺手的入口。轮盘和手势需要先绑定节点，改过按键时以本机设置为准。

想照着一个完整例子搭配这些入口，可以从[使用场景](docs/guide/workflows.md)开始。

## 文档

<a name="插件扩展"></a>
<a name="设置与个性化"></a>

- **让同一节点在多个入口工作** · [节点与 Action](docs/guide/actions.md)解释默认动作与附加动作的区别，以及怎样在不同入口复用节点。
- **加上常用工具、调整外观** · 查阅[插件管理](docs/guide/plugins.md)、[快速输入与待办示例](docs/guide/plugin-workflows.md)、[外观与毛玻璃](docs/guide/appearance.md)，或[浏览插件](https://www.tinyisle.cn/plugins)。
- **试用开发预览** · [Lua 脚本](docs/guide/lua-scripts.md)用于编写可执行节点，[桌面宿主 MCP](docs/guide/desktop-host-mcp.md)用于本机客户端连接。仅适用于已显示相应入口的构建，详见[版本说明](docs/README.md#开发预览)。
- **查看完整说明** · [用户手册](docs/README.md) · [功能索引](docs/features.md) · [产品功能资料](docs/product/README.md)

## 帮助与社区

[问题列表](https://github.com/tiny-isle/MioKit/issues) · [报告问题](https://github.com/tiny-isle/MioKit/issues/new?template=bug_report.md) · [提出建议](https://github.com/tiny-isle/MioKit/issues/new?template=feature_request.md) · [贡献指南](docs/contributing.md) · [插件开发 CodeAgent](https://github.com/tiny-isle/MioKit.CodeAgent)
