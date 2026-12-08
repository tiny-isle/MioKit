<a name="miokit"></a>
<h1 align="center">MioKit</h1>

<p align="center">一款可扩展的 Windows 桌面效率工具。<br>用键盘找应用和资料，用鼠标调用常用操作。</p>

<p align="center"><a href="https://apps.microsoft.com/detail/9n64fzj6nsk3">从 Microsoft Store 安装</a>　·　<strong><a href="docs/README.md#第一次使用从这里开始">跟着手册上手 →</a></strong></p>

<p align="center">
  <a href="docs/guide/search.md#第一次搜索打开记事本"><img src="assets/images/readme/search-home-dark.webp" width="100%" alt="MioKit 完整搜索窗口，输入框为空，下方显示固定的入口和最近用过的项目。"></a>
</p>

<a name="功能一览"></a>

## MioKit 能做什么？

- **[搜索与启动](#搜索与启动)**　找应用、复制路径，或一次打开整组项目资料。
- **[键盘与鼠标](#选一种顺手的打开方式)**　按键直达，在面板上点选，或用鼠标画手势。
- **[自动化与 AI](#自动化与-ai)**　用脚本处理重复步骤，让本机客户端调用开放的工具。
- **[插件扩展](#插件与节点扩展)**　添加计算、待办等工具，让搜索结果多一种操作。
- **[外观与布局](#外观与布局)**　调整明暗、毛玻璃，以及面板和轮盘的布局。

<a name="为什么使用-miokit"></a>
<a name="可以怎样用"></a>
<a name="一个项目目录收录一次"></a><a name="一个项目目录只收录一次"></a>
<a name="自定义启动为常用工作环境设置入口"></a>

<a name="把一个项目收拾好"></a>

## 搜索与启动

赶着开会时，输入名字就能打开已收录的会议纪要。要把资料的位置发给同事，可以在文件夹结果上选 **复制路径**。项目资料多时，用**启动窗**分好类，每次挑需要的打开；如果每次都要开同样几项，就把编辑器、文档和目录加进一个[启动组合](docs/guide/quick-launch.md#创建启动组合)，一次发起。

比如把「客户资料」[加入自定义启动](docs/guide/quick-launch.md#添加文件或文件夹)后，搜索能找到它，启动窗里点 **添加节点** 也能选到它。这个可以反复调用的文件夹入口就叫**节点**。以后给它配快捷键也不用重新填写路径。算式答案之类的临时搜索结果，则要看它支持哪些操作。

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

[从打开记事本练起，再试着复制文件夹路径 →](docs/guide/search.md#第一次搜索打开记事本)

### 节点快捷键

如果你一天要看好几次同一份工作清单，可以把它收录为文件启动项，再从这条结果的菜单打开 **全局快捷键设置**。录入并保存一个空闲组合，以后按这个组合就能打开清单。

[给常用项目设置快捷键 →](docs/guide/actions.md#把常用节点固定到首页或设快捷键)

<a name="启动窗按项目和用途收纳"></a>
<a name="给每个项目一个地方"></a>
<a name="便捷拖拽找到一次放到需要的位置"></a>
<a name="按项目摆好应用和资料"></a>

### 启动窗

开会时先看议程，会后再整理纪要。把这两份文档和项目目录放进同一个分类，按 <kbd>Ctrl</kbd> + <kbd>Space</kbd> 呼出启动窗，点这次要用的图标。下次开会，资料还在同一页。

[建一个分类，把已有的文件夹入口放进去 →](docs/guide/launcher.md#创建分类)

<a name="把动作放到鼠标旁"></a>
<a name="鼠标不离开当前应用"></a>

## 习惯用鼠标

<a name="主面板跟随当前软件切换动作"></a>

### 主面板

手在鼠标上时，按一下中键就能看到一组可点的格子。把各个软件里都要用的文件夹放到上半区。下半区可以按应用分别布置，例如在浏览器里显示资料目录，切回编辑器时显示工作文档。

[把一个文件夹加进主面板，再点一次打开 →](docs/guide/main-panel.md#第一次配置)

<a name="轮盘在鼠标周围选择动作"></a>

### 轮盘

有几项工具需要挑着用，可以给它们各绑一个扇区。图中右侧的文件夹是「示例工作区」。

<p align="center"><img src="assets/images/manual/radial-run.webp" width="320" alt="轮盘实录。扇区高亮时，中心显示对应的入口名称。"></p>

1. **按住右键拖动**，直到轮盘出现。
2. **保持按住**，指向右侧文件夹，核对高亮扇区和中心名称。
3. **松开右键**，资源管理器会打开已绑定的目录。

图中演示了扇区高亮和子轮盘切换；松开后的资源管理器窗口在画面之外。

[给轮盘绑定一个扇区，试着从指针旁打开目录 →](docs/guide/radial-menu.md#第一次配置)

<a name="鼠标手势把熟悉的动作绑定到轨迹"></a>

### 鼠标手势

有些动作已经熟到不用看菜单。比如常要翻会议纪要，可以先把这份文档收录，再给「上」这条轨迹绑定它。按住鼠标侧键 X1，向上划一笔再松开，纪要就会用关联程序打开。

[绑定一条向上手势，试着划一次 →](docs/guide/mouse-gestures.md#第一次配置)

<a name="开发预览"></a>
<a name="想再扩展-miokit"></a>

## 自动化与 AI

想把自己常用的处理步骤保存下来，可以在托盘菜单有 **脚本设置** 时编写 Lua 脚本。保存后就能按名字搜索运行，也可以绑到主面板或手势上。[从一个可验证的计算脚本开始](docs/guide/lua-scripts.md)

如果 **AI 设置** 里有 **启用 MCP 服务**，你可以主动开启本机连接，让同一台 Windows 上兼容的客户端发现并请求调用 MioKit 对它开放的工具。实际有哪些工具，以连接后显示的列表为准。[查看连接步骤、核对工具列表并关闭服务](docs/guide/desktop-host-mcp.md)

<a name="插件扩展"></a>

## 插件与节点扩展

想在搜索框里算个数，可以装表达式计算插件；想在桌面留一份待办，可以给任务组打开小窗。这两件事用到的扩展不同：插件能增加**搜索结果**，也能提供可以放进面板的**节点**，还可以给兼容的结果加一项菜单操作（Action），例如待办任务组的 **打开小窗**。

[安装插件并找到它提供的入口](docs/guide/plugins.md) · [试用快速输入和待办清单](docs/guide/plugin-workflows.md)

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
