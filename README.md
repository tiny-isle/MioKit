<a name="miokit"></a>
<h1 align="center">MioKit</h1>

<p align="center">在 Windows 上，用键盘找应用和文件夹，用鼠标调用手边的常用动作。</p>

<p align="center"><strong><a href="docs/README.md#第一次使用从这里开始">跟着手册试一次搜索</a></strong></p>

<p align="center">
  <a href="docs/guide/search.md#第一次搜索打开记事本"><img src="assets/images/readme/search-home-dark.webp" width="100%" alt="MioKit 搜索框整窗实拍。输入框为空，下方是固定节点和最近使用。"></a>
</p>

<p align="center"><em>搜索框还没输入关键词。固定的入口和最近用过的项目就在眼前。</em></p>

<p align="center"><a href="https://apps.microsoft.com/detail/9n64fzj6nsk3">从 Microsoft Store 安装</a> · <a href="https://www.tinyisle.cn/">官方网站</a></p>

<a name="为什么使用-miokit"></a>
<a name="可以怎样用"></a>
<a name="功能一览"></a>
<a name="一个项目目录只收录一次"></a>
<a name="搜索结果与快捷操作"></a>
<a name="几个键找到并打开"></a>
<a name="自定义启动为常用工作环境设置入口"></a>
<a name="用键盘找到下一步"></a>
<a name="快速开始"></a>
<a name="默认呼出方式"></a>

## 习惯用键盘

**想打开一个应用或文件夹？** 按 `Alt + Space` 打开[搜索框](docs/guide/search.md)，输入名称，选中后按 `Enter`。刚装好可以先试[打开记事本](docs/guide/search.md#第一次搜索打开记事本)。搜不到自己的项目目录，就先[把它加到快速启动](docs/guide/quick-launch.md#添加文件或文件夹)。

同一条搜索结果，按 `Enter` 是打开；如果只想把文件夹的地址发给同事，选中结果后按 `Alt`，点[复制路径](docs/guide/search.md#复制文件夹的路径)。常用目录还可以[固定到搜索首页或设快捷键](docs/guide/actions.md#把常用节点固定到首页或设快捷键)。

<a name="启动窗按项目和用途收纳"></a>
<a name="给每个项目一个地方"></a>
<a name="便捷拖拽找到一次放到需要的位置"></a>
<a name="按项目摆好应用和资料"></a>

**每天都要打开同一组东西？** 按 `Ctrl + Space` 呼出[启动窗](docs/guide/launcher.md)，把项目目录、编辑器和文档放在一个分类里，到用时点图标。已收录的入口可以[从节点面板拖进去](docs/guide/drag-and-drop.md)，新文件也可以直接从资源管理器拖入。

<p align="center">
  <a href="docs/guide/launcher.md"><img src="assets/images/readme/launcher-dark.webp" width="720" alt="完整的深色毛玻璃启动窗。左侧是分类，日常工作分类中有项目目录、会议纪要和常用应用。"></a>
</p>

<a name="主面板跟随当前软件切换动作"></a>
<a name="把动作放到鼠标旁"></a>
<a name="轮盘在鼠标周围选择动作"></a>
<a name="鼠标手势把熟悉的动作绑定到轨迹"></a>
<a name="鼠标不离开当前应用"></a>

## 习惯用鼠标

不用先把手移到键盘上。在当前窗口里，想点一个图标、朝一个方向选，还是直接划一下，分别用这三个入口：

- **按一下中键：** 打开[主面板](docs/guide/main-panel.md)，点你要用的动作。上方可以放一直要用的工具，下方随当前应用切换，比如只在浏览器里显示发布清单。
- **按住右键拖动：** 呼出[轮盘](docs/guide/radial-menu.md)，指向已绑定的扇区再松手。想在指针旁挑一个常用动作，可以用它。
- **按住侧键 X1 划一下：** 用[鼠标手势](docs/guide/mouse-gestures.md)执行事先绑定的动作。比如把「向上划」设成打开项目目录，熟悉后就不用再看菜单。

以上是默认触发方式，轮盘和手势要先绑定动作。第一次用鼠标入口，我建议先试[主面板：放一个常用文件夹](docs/guide/main-panel.md#第一次配置)。

<p align="center">
  <a href="docs/guide/main-panel.md"><img src="assets/images/readme/main-panel-dark.webp" width="300" alt="完整的深色毛玻璃主面板。上方是常用区，下方是 Microsoft Edge 对应的发布页。"></a>
</p>

<a name="插件扩展"></a>
<a name="设置与个性化"></a>
<a name="按需添加工具调整外观"></a>
<a name="开发预览"></a>

## 文档

- [用户手册](docs/README.md) · [首次启动](docs/user-guide.md#首次启动) · [键盘和鼠标搭配使用](docs/guide/workflows.md)
- [功能索引](docs/features.md) · [产品功能资料](docs/product/README.md) · [外观与毛玻璃](docs/guide/appearance.md)
- [插件管理](docs/guide/plugins.md) · [快速输入与待办](docs/guide/plugin-workflows.md) · [用脚本重复执行常用操作](docs/guide/lua-scripts.md) · [让本机 AI 客户端连接 MioKit](docs/guide/desktop-host-mcp.md)

## 帮助与社区

[问题列表](https://github.com/tiny-isle/MioKit/issues) · [报告问题](https://github.com/tiny-isle/MioKit/issues/new?template=bug_report.md) · [提出建议](https://github.com/tiny-isle/MioKit/issues/new?template=feature_request.md) · [贡献指南](docs/contributing.md) · [插件开发 CodeAgent](https://github.com/tiny-isle/MioKit.CodeAgent)
