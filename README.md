<a name="miokit"></a>
<h1 align="center">MioKit</h1>

<p align="center"><strong>把常用应用、文件和动作放在手边。</strong></p>

<p align="center">
  <strong><a href="https://apps.microsoft.com/detail/9n64fzj6nsk3">从 Microsoft Store 安装</a></strong> ·
  <a href="docs/README.md">用户手册</a> ·
  <a href="https://www.tinyisle.cn/">官方网站</a>
</p>

<p align="center">
  <a href="docs/guide/search.md"><img src="assets/images/readme/search-home-dark.webp" width="100%" alt="深色毛玻璃搜索框首页，未输入关键词。上方「固定节点」展示多款常用应用，下方「最近使用」展示应用入口"></a>
</p>

<p align="center"><em>未输入关键词时，搜索框首页同时显示「固定节点」和「最近使用」。图为官网素材库于 2026 年 12 月 2 日归档的 Windows 客户端实拍。</em></p>

MioKit 是 Windows 上的效率工作台。应用、文件、文件夹和插件功能都可以作为节点复用。同一个项目目录可以用键盘搜到，也可以放进启动窗，或留在鼠标中键呼出的主面板里。

## 快速开始

<a name="默认呼出方式"></a>

1. 从 [Microsoft Store](https://apps.microsoft.com/detail/9n64fzj6nsk3) 安装并打开 MioKit。按提示完成[首次启动](docs/user-guide.md#首次启动)。
2. 默认按 `Alt + Space` 呼出搜索框，输入「记事本」，选中结果后按 `Enter` 打开应用。想看同一结果还支持什么操作，参阅[搜索框教程](docs/guide/search.md)。
3. 想整理自己的入口，默认按 `Ctrl + Space` 打开启动窗，或按鼠标中键打开主面板。若改过按键，请以本机设置为准。

## 功能一览

<a name="为什么使用-miokit"></a>
<a name="可以怎样用"></a>
<a name="搜索结果与快捷操作"></a>
<a name="便捷拖拽找到一次放到需要的位置"></a>
<a name="自定义启动为常用工作环境设置入口"></a>
<a name="启动窗按项目和用途收纳"></a>
<a name="主面板跟随当前软件切换动作"></a>
<a name="轮盘在鼠标周围选择动作"></a>
<a name="鼠标手势把熟悉的动作绑定到轨迹"></a>

- **临时找应用或文件夹**。用[搜索框](docs/guide/search.md)输入名称、拼音或别名，从匹配结果直接打开。结果支持哪些附加操作，取决于[节点与 Action](docs/guide/actions.md)。
- **把项目入口放在一起**。在[启动窗](docs/guide/launcher.md)的分类里集中放编辑器、项目目录和文档。若每天都要打开同一批内容，可以用[启动组合](docs/guide/quick-launch.md)一起发起。
- **把高频动作放在鼠标旁**。用[主面板](docs/guide/main-panel.md)的全局区保留共用工具，下方还可按当前软件显示专属动作。想在指针旁选择，或用一笔轨迹执行，就先配置[轮盘](docs/guide/radial-menu.md)或[鼠标手势](docs/guide/mouse-gestures.md)。

<p align="center">
  <a href="docs/guide/launcher.md"><img src="assets/images/readme/launcher-dark.webp" width="100%" alt="深色毛玻璃启动窗。日常工作分类里有项目目录、会议纪要，以及 Microsoft Edge、Word、Excel 等常用应用"></a>
</p>

<p align="center"><em>日常工作分类，把项目资料与常用应用放在一起。Windows 开发版实拍，深色毛玻璃，独立演示数据。</em></p>

<p align="center">
  <a href="docs/guide/main-panel.md"><img src="assets/images/readme/main-panel-dark.webp" width="300" alt="深色毛玻璃主面板。上方常用区有项目目录、会议纪要和办公应用，下方是 Microsoft Edge 场景的发布页"></a>
</p>

<p align="center"><em>主面板上方保留项目目录和会议纪要，下方随当前应用切换。这里显示 Microsoft Edge 对应的「发布」动作页，与上方启动窗为同批开发版实拍。</em></p>

## 文档

<a name="插件扩展"></a>
<a name="设置与个性化"></a>

- [用户手册](docs/README.md) · [使用场景](docs/guide/workflows.md) · [功能索引](docs/features.md) · [产品功能资料](docs/product/README.md)
- [拖拽与节点面板](docs/guide/drag-and-drop.md) · [插件管理](docs/guide/plugins.md) · [浏览插件](https://www.tinyisle.cn/plugins) · [外观与毛玻璃](docs/guide/appearance.md)
- [开发预览：Lua 脚本与桌面宿主 MCP](docs/README.md#开发预览)（仅适用于已显示相应入口的构建）

## 帮助与社区

[问题列表](https://github.com/tiny-isle/MioKit/issues) · [报告问题](https://github.com/tiny-isle/MioKit/issues/new?template=bug_report.md) · [提出建议](https://github.com/tiny-isle/MioKit/issues/new?template=feature_request.md) · [贡献指南](docs/contributing.md) · [插件开发 CodeAgent](https://github.com/tiny-isle/MioKit.CodeAgent)
