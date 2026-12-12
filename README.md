<a name="miokit"></a>
<h1 align="center">MioKit</h1>

<p align="center">Windows 快速启动工具。<br>打几个字找应用，用鼠标手势打开常用文件夹。</p>

<p align="center"><a href="https://apps.microsoft.com/detail/9n64fzj6nsk3">从 Microsoft Store 安装</a> · <a href="docs/user-guide.md#首次启动">首次设置</a></p>

<p align="center"><strong><a href="docs/guide/search.md#第一次搜索打开记事本">试着打开记事本</a></strong><br><kbd>Alt</kbd> + <kbd>Space</kbd> → 输入「记事本」 → <kbd>Enter</kbd></p>

<p align="center"><a href="docs/guide/search.md#第一次搜索打开记事本"><img src="assets/images/readme/search-home-dark.webp" width="100%" alt="MioKit 搜索首页，上排固定了记事本和示例工作区等，下排显示最近使用的项目。"></a></p>

上排是自己固定的项目，下排是最近用过的。刚装好时，这里可能还是空的。

<a name="功能一览"></a>

## MioKit 能做什么？

- [找应用和文件夹](#搜索与启动) · 用拼音首字母搜索，顺手复制路径。
- [整理项目资料](#把项目文件和工具放在一起) · 把文档和工具放在一起，单独点开或一次全开。
- [用鼠标打开常用工具](#习惯用鼠标) · 点格子、选方向，或画一条手势。
- [装插件](#插件扩展) · 在搜索框里算数，或把待办清单放在桌面上。
- [换外观](#外观与布局) · 调整颜色、毛玻璃和面板布局。
- [运行脚本或连接 AI](#自动化与-ai) · 试用 Lua 脚本和本机 AI 连接（开发预览）。

<a name="为什么使用-miokit"></a><a name="可以怎样用"></a>
<a name="一个项目目录收录一次"></a><a name="一个项目目录只收录一次"></a>
<a name="自定义启动为常用工作环境设置入口"></a><a name="把一个项目收拾好"></a>
<a name="选一种顺手的打开方式"></a><a name="用键盘找到下一步"></a>
<a name="默认呼出方式"></a><a name="习惯用键盘"></a>
<a name="搜索结果与快捷操作"></a><a name="几个键找到并打开"></a>
<a name="快速开始"></a><a name="搜索框"></a>

## 搜索与启动

每次找资料都要一层层点进文件夹？把它[加到 MioKit，取名「示例工作区」](docs/guide/search.md#找到同一个文件夹)。下次按 `Alt + Space`，打拼音首字母 `slgzq` 就能找到它。

- 按 `Enter`，在资源管理器里打开文件夹。
- 右键点搜索结果，选 **[复制路径](docs/guide/search.md#复制文件夹的路径)**，就能把地址粘贴到记事本。
- 在右键菜单里选 **[固定到首页](docs/guide/actions.md#把常用节点固定到首页或设快捷键)**，下次打开搜索框，直接点上排的文件夹。

<a name="节点快捷键"></a>

每天都要用？在同一个菜单里选 **全局快捷键设置**，给它[设一组快捷键](docs/guide/actions.md#把常用节点固定到首页或设快捷键)，以后连搜索框也不用打开。

<a name="启动窗按项目和用途收纳"></a><a name="给每个项目一个地方"></a>
<a name="便捷拖拽找到一次放到需要的位置"></a><a name="按项目摆好应用和资料"></a>
<a name="启动窗"></a>

## 把项目文件和工具放在一起

按 <kbd>Ctrl</kbd> + <kbd>Space</kbd> 打开**启动窗**，新建「日常工作」分类，把项目文件夹、会议纪要和编辑器放进去。开会时只点会议纪要，写文档时再点编辑器。

<p align="center"><img src="assets/images/readme/launcher-dark.webp" width="620" alt="启动窗左侧选中了日常工作，右侧列出了文件夹、文档和应用。"></p>

- 想自己挑着开，先[创建分类，再把文件拖进去](docs/guide/launcher.md#创建分类)。
- 每次都要一起开，就[把它们做成启动组合](docs/guide/quick-launch.md#创建启动组合)。搜组合名，按一次回车就能打开这几项。

[看动图，先从启动窗打开项目，再用轮盘调出会议议程](docs/guide/workflows.md#开会前打开项目和议程)

<a name="把动作放到鼠标旁"></a><a name="鼠标不离开当前应用"></a>

## 习惯用鼠标

想用鼠标打开启动窗，有三种办法，挑一个顺手的就行。设置时，在列表里搜「启动器」。下面用的都是默认按键。

<a name="主面板跟随当前软件切换动作"></a>

### 主面板

按一下鼠标中键，在上半区点一个空格，选 **启动器**。下次按中键，点这个格子就能打开启动窗。上半区在各个软件里都一样，下半区可以[随当前软件切换](docs/guide/main-panel.md#全局区与应用区)。

<p align="center"><img src="assets/images/manual/motion/main-panel.webp" width="250" alt="中键呼出主面板，启动器在上半区，下半区显示当前应用可用的工具。"></p>

[给主面板加第一个按钮](docs/guide/main-panel.md#第一次配置)

<a name="轮盘在鼠标周围选择动作"></a>

### 轮盘

在轮盘设置里，把 **启动器** 放在上方。按住右键拖出轮盘，往上移，等中心显示「启动器」再松开。临时改主意，把指针移回中心再松开就能取消。

<p align="center"><img src="assets/images/manual/radial-run.webp" width="330" alt="轮盘上方是启动器，右侧是示例工作区。指向不同方向时，高亮位置和中心名称一起变化。"></p>

[设置一个方向，试试打开和取消](docs/guide/radial-menu.md#第一次配置)

<a name="鼠标手势把熟悉的动作绑定到轨迹"></a>

### 鼠标手势

给「上」这条手势选好 **启动器**。按住鼠标侧键 `X1` 向上划，画完就松手。识别成功后，启动窗就会打开。想先确认名称，画完继续按住，等卡片出现后移到「启动器」上再松开。

<p align="center"><img src="assets/images/manual/motion/gesture-candidate.webp" width="320" alt="向上划后稍作停顿，候选卡片显示启动器、匹配度和方向。"></p>

[设置向上手势](docs/guide/mouse-gestures.md#第一次配置) · [卡片出现后怎么选或取消](docs/guide/mouse-gestures.md#停顿后选择候选)

<a name="插件与节点扩展"></a>

## 插件扩展

装好[表达式计算](docs/guide/plugins.md#安装表达式计算)，在搜索框输入 `calc`，按 `Tab`，再输入 `12*8`。看到 `96` 后按回车，就能把结果粘贴到别处。

还可以用[快速输入](docs/guide/plugin-workflows.md#快速输入把一句话送进空白编辑器)填写常用回复，或把[待办清单里的一个任务组](docs/guide/plugin-workflows.md#待办清单把一个任务组留在桌面)单独放在桌面上。

<a name="设置与个性化"></a><a name="按需添加工具调整外观"></a>

## 外观与布局

右键单击任务栏通知区域的 MioKit 图标，选 **基础设置**，就能[改明暗、主题色和毛玻璃效果](docs/guide/appearance.md)。常用工具太多放不下，可以[增加主面板的格子](docs/guide/main-panel.md#调整布局与呼出行为)，也可以[给轮盘再加一圈](docs/guide/radial-menu.md#圈层和布局)。

<a name="开发预览"></a><a name="想再扩展-miokit"></a>

## 自动化与 AI

以下功能还在开发预览中。先看看自己的版本有没有这些选项。

- 托盘菜单里有 **脚本设置**，可以[写一段 Lua 脚本](docs/guide/lua-scripts.md#新建并保存脚本)，从搜索框运行，让它弹出一条通知。
- 在 **基础设置 → AI 设置** 里看到 **启用 MCP 服务**，可以[连接本机的 AI 客户端](docs/guide/desktop-host-mcp.md)，查看它能调用哪些工具，以及用完怎么关。

<a name="文档"></a>

## 继续阅读

[用户手册](docs/README.md) · [按功能查用法](docs/features.md) · [设置选项详解](docs/product/README.md) · [常见问题](docs/user-guide.md#常见问题)

## 帮助与社区

[查看已知问题](https://github.com/tiny-isle/MioKit/issues) · [报告问题](https://github.com/tiny-isle/MioKit/issues/new?template=bug_report.md) · [提出建议](https://github.com/tiny-isle/MioKit/issues/new?template=feature_request.md) · [贡献指南](docs/contributing.md) · [官方网站](https://www.tinyisle.cn/) · [开发插件](https://github.com/tiny-isle/MioKit.CodeAgent)
