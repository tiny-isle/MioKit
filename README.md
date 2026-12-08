<a name="miokit"></a>
<h1 align="center">MioKit</h1>

<p align="center">一款可扩展的 Windows 桌面效率工具。<br>搜名字打开应用，把一个项目的工具和资料放在一起，也能用鼠标直接打开常看的文档。</p>

<p align="center"><a href="https://apps.microsoft.com/detail/9n64fzj6nsk3">从 Microsoft Store 安装</a>　·　<strong><a href="docs/README.md#第一次使用从这里开始">第一次使用 →</a></strong></p>

<p align="center">
  <a href="docs/guide/search.md#第一次搜索打开记事本"><img src="assets/images/readme/search-home-dark.webp" width="100%" alt="MioKit 完整搜索窗口，输入框为空，下方显示固定的入口和最近用过的项目。"></a>
</p>

<a name="功能一览"></a>

## MioKit 能做什么？

- **[搜索与启动](#搜索与启动)**　找应用或资料，复制文件夹路径。[看启动窗打开项目 →](#启动窗)
- **[键盘与鼠标](#选一种顺手的打开方式)**　给常用操作挑个顺手的入口。[看轮盘怎么选 →](#轮盘)
- **[自动化与 AI](#自动化与-ai)**　把重复步骤写成脚本，或让本机 AI 客户端调用已开放的工具。
- **[插件扩展](#插件与节点扩展)**　在搜索框里算数，给待办清单开一个小窗。
- **[外观与布局](#外观与布局)**　换主题与毛玻璃，调整主面板的格子和轮盘的圈层。

<a name="为什么使用-miokit"></a>
<a name="可以怎样用"></a>
<a name="一个项目目录收录一次"></a><a name="一个项目目录只收录一次"></a>
<a name="自定义启动为常用工作环境设置入口"></a>

<a name="把一个项目收拾好"></a>

## 搜索与启动

假设你把 MioKit 用户手册下载到了电脑上。把手册目录[加入自定义启动](docs/guide/quick-launch.md#添加文件或文件夹)，取名「MioKit 手册」。以后输入这个名字就能打开目录，要把位置发给别人时，可以在搜索结果上选 **复制路径**。

这个收录好的目录在 MioKit 里就是一个**节点**。在启动窗点 **添加节点**，可以直接选刚才的「MioKit 手册」，以后也能给它配快捷键。如果写教程时总要同时开手册和编辑器，可以把两项加进一个[启动组合](docs/guide/quick-launch.md#创建启动组合)。

## 选一种顺手的打开方式

**键盘入口**　[搜索框](#搜索框) · [节点快捷键](#节点快捷键) · [启动窗](#启动窗)<br>
**鼠标入口**　[主面板](#主面板) · [轮盘](#轮盘) · [鼠标手势](#鼠标手势)

下面列的是默认呼出方式。已经改过按键时，以自己的设置为准。

<a name="用键盘找到下一步"></a>
<a name="默认呼出方式"></a>

## 习惯用键盘

<a name="搜索结果与快捷操作"></a>
<a name="几个键找到并打开"></a>
<a name="快速开始"></a>

### 搜索框

<kbd>Alt</kbd> + <kbd>Space</kbd> 呼出搜索　→　输入「记事本」　→　<kbd>Enter</kbd> 打开

想把资料目录的地址发给同事，就搜已收录的文件夹。等右下角出现提示，单按 <kbd>Alt</kbd>，选 **复制路径**。

[从打开记事本练起，再试着复制文件夹路径 →](docs/guide/search.md#第一次搜索打开记事本) · [用别名找文件夹](docs/guide/search.md#用拼音或别名找回这个文件夹)

### 节点快捷键

如果你一天要看好几次同一份工作清单，可以把它收录为文件启动项，再从这条结果的菜单打开 **全局快捷键设置**。录入并保存一个空闲组合，以后按这个组合就能打开清单。

[给常用项目设置快捷键 →](docs/guide/actions.md#把常用节点固定到首页或设快捷键)

<a name="启动窗按项目和用途收纳"></a>
<a name="给每个项目一个地方"></a>
<a name="便捷拖拽找到一次放到需要的位置"></a>
<a name="按项目摆好应用和资料"></a>

### 启动窗

写 MioKit 教程时，改文字要开编辑器，核对步骤要翻手册。可以建一个「MioKit 文档」分类，把编辑器和手册目录放到同一页。按 <kbd>Ctrl</kbd> + <kbd>Space</kbd> 呼出启动窗，点这次需要的那一项。

<p align="center"><img src="assets/images/readme/launcher-dark.webp" width="600" alt="MioKit 启动窗实拍。左侧选中日常工作分类，右侧并排显示文件夹和应用入口。"></p>

[创建分类，把手册目录加进去 →](docs/guide/launcher.md#创建分类)

<a name="把动作放到鼠标旁"></a>
<a name="鼠标不离开当前应用"></a>

## 习惯用鼠标

<a name="主面板跟随当前软件切换动作"></a>

### 主面板

如果你经常在几个软件之间切换，可以把 **MioKit 启动器**放进主面板的全局区，再把只在某个软件里用的动作放进应用区。按一下鼠标中键呼出面板：上半区一直保留，下面的格子跟着当前应用切换。

<p align="center"><img src="assets/images/manual/motion/main-panel.webp" width="268" alt="MioKit 主面板呼出后，上半区有启动器，下半区显示当前应用的入口，随后面板收起。"></p>

[给主面板加一个入口 →](docs/guide/main-panel.md#第一次配置) · [分别设置全局区和应用区](docs/guide/main-panel.md#全局区与应用区)

<a name="轮盘在鼠标周围选择动作"></a>

### 轮盘

想在鼠标旁挑一个动作，可以把常用的 MioKit 入口分别绑到几个方向。图中的上方是 **启动器**，右侧是 **示例工作区**。按住右键拖出轮盘，移向某个扇区，中心会显示当前选中的名称。确认后松开即可执行，移回中心再松开则取消。

<p align="center"><img src="assets/images/manual/radial-run.webp" width="320" alt="MioKit 轮盘中有启动器、示例工作区和更多动作，移动时扇区与中心名称一起变化。"></p>

[绑定第一个扇区，试一次选中与取消 →](docs/guide/radial-menu.md#第一次配置)

<a name="鼠标手势把熟悉的动作绑定到轨迹"></a>

### 鼠标手势

如果每次都是为了打开 **MioKit 启动器**，可以给它绑定一条「上」手势。配置好后，按住鼠标侧键 <kbd>X1</kbd> 向上划，稍作停顿。看到候选卡片写着「启动器」，就知道这笔被认成了哪个动作。

<p align="center"><img src="assets/images/manual/motion/gesture-candidate.webp" width="360" alt="向上划出轨迹后，MioKit 显示候选卡片：启动器，匹配度 100%，上。"></p>

[绑定一条向上手势 →](docs/guide/mouse-gestures.md#第一次配置) · [停顿后怎样选候选](docs/guide/mouse-gestures.md#停顿后选择候选)

<a name="开发预览"></a>
<a name="想再扩展-miokit"></a>

## 自动化与 AI

想把自己常用的处理步骤保存下来，可以在托盘菜单有 **脚本设置** 时编写 Lua 脚本。保存后就能按名字搜索运行，也可以绑到主面板或手势上。[从一个可验证的计算脚本开始](docs/guide/lua-scripts.md) · [看脚本弹出通知](docs/guide/lua-scripts.md#让已验证的脚本从其他入口运行)

如果 **AI 设置** 里有 **启用 MCP 服务**，你可以主动开启本机连接，让同一台 Windows 上兼容的客户端发现并请求调用 MioKit 对它开放的工具。实际有哪些工具，以连接后显示的列表为准。[查看连接步骤、核对工具列表并关闭服务](docs/guide/desktop-host-mcp.md)

<a name="插件扩展"></a>

## 插件与节点扩展

想在搜索框里算个数，可以装表达式计算插件；想在桌面留一份待办，可以给任务组打开小窗。这两件事用到的扩展不同：插件能增加**搜索结果**，也能提供可以放进面板的**节点**，还可以给兼容的结果加一项菜单操作（Action），例如待办任务组的 **打开小窗**。

[安装插件并找到它提供的入口](docs/guide/plugins.md) · [在搜索框算一笔](docs/guide/plugins.md#装好后用一个算式确认入口) · [试用快速输入和待办清单](docs/guide/plugin-workflows.md)

<a name="设置与个性化"></a>
<a name="按需添加工具调整外观"></a>

## 外观与布局

想让搜索框和桌面搭配，可以选亮色、深色或跟随系统，再挑主题色板；支持背景模糊时，还可以打开窗口毛玻璃。常用操作多了，可以调整主面板的格子布局，或给轮盘增加一圈，把常用项留在容易选的位置。

[调整外观与毛玻璃](docs/guide/appearance.md) · [调整面板布局](docs/guide/main-panel.md#调整布局与呼出行为) · [设置轮盘圈层](docs/guide/radial-menu.md#圈层和布局)

<a name="文档"></a>

## 继续阅读

按任务找步骤？[打开用户手册的五类教程](docs/README.md#功能使用教程)。

- [Microsoft Store 安装](https://apps.microsoft.com/detail/9n64fzj6nsk3) · [首次启动](docs/user-guide.md#首次启动) · [用户手册](docs/README.md)
- [功能索引](docs/features.md) · [键盘和鼠标搭配使用](docs/guide/workflows.md) · [外观与毛玻璃](docs/guide/appearance.md)

## 帮助与社区

[问题列表](https://github.com/tiny-isle/MioKit/issues) · [报告问题](https://github.com/tiny-isle/MioKit/issues/new?template=bug_report.md) · [提出建议](https://github.com/tiny-isle/MioKit/issues/new?template=feature_request.md) · [贡献指南](docs/contributing.md) · [官方网站](https://www.tinyisle.cn/) · [插件开发 CodeAgent](https://github.com/tiny-isle/MioKit.CodeAgent)
