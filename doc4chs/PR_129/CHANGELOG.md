<a id="index"></a>

# 简中逐键变更 / Changes by key

[返回 PR 正文](https://github.com/ramensoftware/windhawk-translate/pull/129) · [术语](../GLOSSARY.md) · [规范](../STYLE-GUIDE.md) · [理由](REVISION-REPORT.md) · [明细](CHANGELOG.md) · [核验](QA.md)

[Back to PR](https://github.com/ramensoftware/windhawk-translate/pull/129) · [Glossary](../GLOSSARY.md) · [Style](../STYLE-GUIDE.md) · [Rationale](REVISION-REPORT.md) · [Changes](CHANGELOG.md) · [QA](QA.md)

相对[基线](https://github.com/ramensoftware/windhawk-translate/tree/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9)，原有 665 个键中，保留 320 条，修订 292 条，补译 53 条。另新增两条译者署名链接。下列 347 项按文件顺序排列。∅ 表示原译为空，— 表示基线没有该键。剩余时间后缀保留开头的空格。

Of 665 [baseline entries](https://github.com/ramensoftware/windhawk-translate/tree/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9), 320 are unchanged, 292 revised and 53 newly translated. Two new translator credit links bring the list to 347 changes in file order. ∅ marks an empty translation and — marks a key absent from the baseline. The remaining-time suffix keeps its leading space.

逐键表保留英文基线。相对上一轮提交 `4eac7e2`，本轮修订四条已有译文，另按维护者建议新增两条署名链接。两处英文范围的变更见审阅后续。 [审阅后续](REVISION-REPORT.md#pr129-follow-up)

The source column retains the English baseline linked above. Relative to `4eac7e2`, this round revises four existing strings and adds the two credit links requested by the maintainer. The follow-up notes cover the two English scope changes. [Review follow-up](REVISION-REPORT.md#pr129-follow-up)

| 分区 / Area | 修订 / Revised | 补译 / Filled | 保留 / Kept |
|---|---:|---:|---:|
| [安装与卸载](#sec-1) / [Installer](#sec-1) | 31 | 0 | 4 |
| [托盘与工具箱](#sec-2) / [Tray and toolkit](#sec-2) | 33 | 0 | 8 |
| [通用操作与日志](#sec-3) / [Common actions and logs](#sec-3) | 12 | 0 | 22 |
| [模组操作](#sec-4) / [Mod actions](#sec-4) | 7 | 1 | 12 |
| [评价与回复](#sec-5) / [Reviews and replies](#sec-5) | 18 | 0 | 24 |
| [模组状态](#sec-6) / [Mod status](#sec-6) | 4 | 2 | 2 |
| [模组详情与版本](#sec-7) / [Mod details and versions](#sec-7) | 12 | 0 | 20 |
| [模组设置](#sec-8) / [Mod settings](#sec-8) | 14 | 7 | 16 |
| [设置校验与预览](#sec-9) / [Validation and preview](#sec-9) | 11 | 10 | 13 |
| [源代码与更新日志](#sec-10) / [Code and history](#sec-10) | 6 | 0 | 14 |
| [模组高级设置](#sec-11) / [Advanced mod settings](#sec-11) | 17 | 0 | 15 |
| [源码对比与版本切换](#sec-12) / [Source comparison and switching](#sec-12) | 6 | 10 | 0 |
| [批量更新](#sec-13) / [Batch update](#sec-13) | 3 | 0 | 17 |
| [选择与分组](#sec-14) / [Selection and groups](#sec-14) | 7 | 0 | 26 |
| [搜索与首页](#sec-15) / [Search and home](#sec-15) | 7 | 1 | 11 |
| [探索与筛选](#sec-16) / [Discovery and filters](#sec-16) | 6 | 4 | 8 |
| [设置 · 常规](#sec-17) / [General settings](#sec-17) | 8 | 13 | 7 |
| [设置 · 高级](#sec-18) / [Advanced app settings](#sec-18) | 19 | 0 | 6 |
| [设置 · 进程列表](#sec-19) / [Process lists](#sec-19) | 9 | 0 | 3 |
| [备份与导出](#sec-20) / [Backup and export](#sec-20) | 7 | 1 | 15 |
| [导入与还原](#sec-21) / [Import and restore](#sec-21) | 11 | 0 | 24 |
| [关于与更新](#sec-22) / [About and updates](#sec-22) | 13 | 0 | 9 |
| [安装与开发](#sec-23) / [Installation and development](#sec-23) | 7 | 4 | 11 |
| [安全模式与编辑器](#sec-24) / [Safe mode and editor](#sec-24) | 9 | 0 | 10 |
| [网站](#sec-25) / [Website](#sec-25) | 15 | 0 | 23 |
| **基线合计 / Baseline total** | **292** | **53** | **320** |

<a id="sec-1"></a>

## 01　安装与卸载 / Installer

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k1"></a>`setup.^SetupCaption`<br>`$(^Name) v${VERSION_DISPLAY} Setup` | `$(^Name) v${VERSION_DISPLAY}安装程序`<br>→ `$(^Name) v${VERSION_DISPLAY} 安装程序` | 版本号与程序名称之间留空格。<br>Separate the version from the installer or uninstaller label. |
| <a id="k2"></a>`setup.^UninstallCaption`<br>`$(^Name) v${VERSION_DISPLAY} Uninstall` | `$(^Name) v${VERSION_DISPLAY}卸载程序`<br>→ `$(^Name) v${VERSION_DISPLAY} 卸载程序` | 版本号与程序名称之间留空格。<br>Separate the version from the installer or uninstaller label. |
| <a id="k3"></a>`setup.SECTION_MAIN`<br>`$(^NameDA) (required)` | `$(^NameDA)主文件（必选）`<br>→ `$(^NameDA)（必选）` | 去掉原文未指定的“主文件”，保留必选状态。<br>Drop the added “main file” designation and keep “required”. |
| <a id="k4"></a>`setup.SECTION_STARTMENU`<br>`Start Menu Shortcuts` | `开始菜单快捷方式（可选）`<br>→ `开始菜单快捷方式` | 沿用组件名称，去掉额外的“可选”。<br>Keep the shortcut name without the added “optional”. |
| <a id="k5"></a>`setup.SECTION_DESKTOP`<br>`Desktop Shortcut` | `桌面快捷方式（可选）`<br>→ `桌面快捷方式` | 沿用组件名称，去掉额外的“可选”。<br>Keep the shortcut name without the added “optional”. |
| <a id="k7"></a>`setup.INSTALLER_RUNNING`<br>`$(^Name) Setup is already running` | `$(^Name)安装程序运行中`<br>→ `$(^Name) 安装程序已在运行` | 补出安装程序已经在运行的状态，分隔程序名。<br>Clarify that setup is already running and space the program name. |
| <a id="k8"></a>`setup.NON_EMPTY_FOLDER_ERROR`<br>`$(^Name) can't be installed in a non-empty folder` | `$(^Name)无法安装在非空文件夹中`<br>→ `无法将 $(^Name) 安装至非空文件夹` | 先说无法安装，再交代目标文件夹的限制。<br>Lead with the installation failure and explain the folder restriction. |
| <a id="k9"></a>`setup.OPEN_PROGRAM`<br>`&Open $(^NameDA)` | `打开$(^NameDA)(&O)`<br>→ `打开 $(^NameDA)(&O)` | 按英文标出的字母后置访问键，方便辨认。<br>Move the English mnemonic to the end so its letter is visible. |
| <a id="k10"></a>`setup.CLEANCONFIRM`<br>`&Remove the program's settings` | `&移除用户配置`<br>→ `删除程序设置(&R)` | 明确删除的是程序设置，恢复 R 键。<br>Specify program settings rather than a user profile and restore R. |
| <a id="k11"></a>`setup.INSTALLED_HEADER`<br>`Already Installed` | `安装方式`<br>→ `检测到已安装的版本` | 该页报告检测到已有版本，原译写成选择安装方式。<br>The screen reports an existing version. The old heading described installation options. |
| <a id="k12"></a>`setup.INSTALLED_TEXT`<br>`Select the operation to perform.` | `选择需要执行的操作：`<br>→ `请选择要执行的操作。` | 用一致的句式引导用户选择操作。<br>Use a consistent prompt to choose an action. |
| <a id="k13"></a>`setup.INSTALLED_SAME`<br>`$(^NameDA) v${VERSION_DISPLAY} is already installed. Select the operation you want to perform.` | `$(^NameDA) v${VERSION_DISPLAY}已安装在此电脑中，选择您想要执行的操作：`<br>→ `已安装 $(^NameDA) v${VERSION_DISPLAY}。请选择要执行的操作。` | 原译只说已安装，补回选择操作的提示。<br>The old text only reported installation. Restore the prompt to choose an action. |
| <a id="k14"></a>`setup.INSTALLED_OLD`<br>`An older version of $(^NameDA) is installed on your system. Select the operation you want to perform.` | `旧版本的$(^NameDA)已安装在此电脑中，选择您想要执行的操作：`<br>→ `此电脑上已安装旧版 $(^NameDA)。请选择要执行的操作。` | 用一致的句式引导用户选择操作。<br>Use a consistent prompt to choose an action. |
| <a id="k15"></a>`setup.INSTALLED_NEW`<br>`A newer version of $(^NameDA) is already installed! It is not recommended that you install an older version. If you really want to install this older version, it's better to uninstall the current version first. Select the operation you want to perform.` | `新版本的$(^NameDA)已安装在此电脑中！强烈建议您安装新版本，如果您想要安装旧版本，请先卸载当前版本后再安装旧版本。选择您想要执行的操作：`<br>→ `此电脑上已安装较新版本的 $(^NameDA)！不建议降级。如果确实要安装旧版，建议先卸载当前版本。请选择要执行的操作。` | 已有较新版本，原译建议装新版，现明确不建议降级。<br>A newer version is already present. Change “strongly recommend installing the new version” to advice against downgrading. |
| <a id="k16"></a>`setup.REINSTALL`<br>`&Reinstall` | `&重新安装`<br>→ `重新安装(&R)` | 原标记落在汉字前，改为显示英文访问键。<br>Replace a marker before a Chinese character with the visible English access letter. |
| <a id="k17"></a>`setup.UPDATE`<br>`Up&date` | `升级安装`<br>→ `更新(&D)` | 将“升级安装”简化为“更新”，补回 D 键。<br>Change “upgrade installation” to “update” and restore D. |
| <a id="k18"></a>`setup.UNINSTALL`<br>`&Uninstall` | `&卸载`<br>→ `卸载(&U)` | 原标记落在汉字前，改为显示英文访问键。<br>Replace a marker before a Chinese character with the visible English access letter. |
| <a id="k19"></a>`setup.UNINSTALL_CURRENT`<br>`&Uninstall current version` | `&卸载当前版本`<br>→ `卸载当前版本(&U)` | 原标记落在汉字前，改为显示英文访问键。<br>Replace a marker before a Chinese character with the visible English access letter. |
| <a id="k20"></a>`setup.NO_UNINSTALL`<br>`&Do not uninstall` | `&不要卸载`<br>→ `不卸载(&D)` | 原标记落在汉字前，改为显示英文访问键。<br>Replace a marker before a Chinese character with the visible English access letter. |
| <a id="k21"></a>`setup.INSTTYPE_HEADER`<br>`Installation type` | `安装方式`<br>→ `安装类型` | 统一选择页标题与提示中的“安装类型”。<br>Use “installation type” in both heading and prompt. |
| <a id="k22"></a>`setup.INSTTYPE_TEXT`<br>`Select the type of installation to perform.` | `选择您要安装的方式：`<br>→ `请选择安装类型。` | 统一选择页标题与提示中的“安装类型”。<br>Use “installation type” in both heading and prompt. |
| <a id="k23"></a>`setup.INSTTYPE_INTRO`<br>`Welcome to the $(^NameDA) setup wizard. To get started, please select the desired installation type.` | `欢迎来到$(^NameDA)安装程序，选择您的安装方式：`<br>→ `欢迎使用 $(^NameDA) 安装向导。请先选择安装类型。` | 用安装向导常见的欢迎语，分隔产品名。<br>Use a natural wizard greeting and separate the product name. |
| <a id="k24"></a>`setup.INSTTYPE_STANDARD`<br>`&Standard installation (recommended)` | `&标准安装（强烈建议）`<br>→ `标准安装（推荐）(&S)` | 把“强烈建议”调回“推荐”，补回 S 键。<br>Reduce “strongly recommended” to “recommended” and restore S. |
| <a id="k25"></a>`setup.INSTTYPE_STANDARD_DESC`<br>`Install $(^NameDA) for all users on this machine.` | `将为此电脑所有用户安装$(^NameDA)`<br>→ `为此电脑上的所有用户安装 $(^NameDA)。` | 明确安装范围是这台电脑上的所有用户。<br>Specify all users on this computer. |
| <a id="k26"></a>`setup.INSTTYPE_PORTABLE`<br>`&Portable installation` | `&便携式安装`<br>→ `便携式安装(&P)` | 原标记落在汉字前，改为显示英文访问键。<br>Replace a marker before a Chinese character with the visible English access letter. |
| <a id="k27"></a>`setup.INSTTYPE_PORTABLE_DESC`<br>`Extract a portable version of $(^NameDA). In portable mode, all configuration data is stored in the application folder and no information is written to the registry.` | `解压便携式版本$(^NameDA)。在此模式中，所有配置文件都会存放于当前文件夹中且不会写入注册表。`<br>→ `解压 $(^NameDA) 便携版。在便携模式下，所有配置数据均保存在应用程序文件夹，不会向注册表写入任何信息。` | 将“当前文件夹”明确为应用程序文件夹。<br>Identify the application folder instead of the current folder. |
| <a id="k28"></a>`setup.EXTRACTING_FILES`<br>`Extracting files... %s` | `解压文件中... %s`<br>→ `正在解压文件… %s` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k29"></a>`setup.INETC_DOWNLOADING`<br>`Downloading %s` | `下载 %s`<br>→ `正在下载 %s` | 标出正在下载，区别于下载命令。<br>Mark a download in progress rather than a command. |
| <a id="k30"></a>`setup.INETC_CONNECTING`<br>`Connecting...` | `连接中...`<br>→ `正在连接…` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k34"></a>`setup.INETC_PROGRESS`<br>`%dkB (%d%%) of %dkB @ %d.%01dkB/s` | `已下载：%dkB (%d%%) 总大小：%dkB 下载速率：%d.%01dkB/秒`<br>→ `已下载 %d kB (%d%%)，共 %d kB，速度 %d.%01d kB/s` | 分开已下载量、总量和速度，数值与单位留空。<br>Distinguish downloaded size, total and speed, spacing values from units. |
| <a id="k35"></a>`setup.INETC_REMAINING`<br>` (%d %s%s remaining)` | ` (剩余时间：%d %s%s)`<br>→ ` （剩余 %d %s%s）` | 缩短剩余时间后缀，保留拼接空格。<br>Shorten the time suffix and keep the joining space. |

[回目录](#index) · [Index](#index)

<a id="sec-2"></a>

## 02　托盘与工具箱 / Tray and toolkit

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k36"></a>`tray.TRAY_OPEN`<br>`Open &Windhawk` | `打开&Windhawk`<br>→ `打开 Windhawk(&W)` | 按英文标出的字母后置访问键，方便辨认。<br>Move the English mnemonic to the end so its letter is visible. |
| <a id="k37"></a>`tray.TRAY_LOADED_MODS`<br>`Loaded &mods` | `已加载的&模组`<br>→ `已加载的模组(&M)` | 按英文标出的字母后置访问键，方便辨认。<br>Move the English mnemonic to the end so its letter is visible. |
| <a id="k38"></a>`tray.TRAY_TOOLKIT`<br>`&Toolkit` | `打开&Toolkit`<br>→ `工具箱(&T)` | 把“打开 Toolkit”缩为“工具箱”，保留 T。<br>Shorten “Open Toolkit” to the Chinese toolkit label and keep T. |
| <a id="k39"></a>`tray.TRAY_EXIT`<br>`E&xit` | `&退出`<br>→ `退出(&X)` | 按现行 E&xit 使用 X，早期英文标在 E 上。<br>Follow the current X in E&xit. Earlier English used E. |
| <a id="k40"></a>`tray.EXITDLG_TITLE`<br>`Exit Windhawk` | `退出Windhawk`<br>→ `退出 Windhawk` | 分隔中文和相邻的产品名或变量。<br>Separate Chinese from the adjacent name or variable. |
| <a id="k41"></a>`tray.EXITDLG_CONTENT`<br>`Windhawk will exit and all mods will be unloaded. Windhawk will be started automatically on the next system startup, unless the option below is checked.` | `Windhawk将会退出且已加载的模组会失效。Windhawk将会在下次开机后自启，除非您勾选以下选项：`<br>→ `Windhawk 将退出，所有模组都将从进程中卸载。除非勾选下方选项，否则 Windhawk 会在下次系统启动时自动运行。` | “失效”改为从进程中卸载，保留下次启动条件。<br>Replace “stop working” with unloading from processes and retain the startup condition. |
| <a id="k42"></a>`tray.EXITDLG_CHECKBOX_AUTOSTART`<br>`Don't start automatically on the next system startup` | `不要在下次开机后自启`<br>→ `下次开机时不自动启动` | 明确复选框影响下次开机时的自动启动。<br>Specify automatic startup at the next boot. |
| <a id="k43"></a>`tray.EXITDLG_BUTTON_EXIT`<br>`E&xit Windhawk` | `&退出Windhawk`<br>→ `退出 Windhawk(&X)` | 按现行 E&xit 使用 X，早期英文标在 E 上。<br>Follow the current X in E&xit. Earlier English used E. |
| <a id="k45"></a>`tray.NOTIFICATION_UPDATE_APP`<br>`A new version of Windhawk is available` | `新版本可供使用`<br>→ `Windhawk 有新版本` | 点明有新版的是 Windhawk，区别于模组更新。<br>Name Windhawk as the product with a new version to distinguish mod updates. |
| <a id="k46"></a>`tray.NOTIFICATION_UPDATE_APP_MOD`<br>`A new version of Windhawk is available, and one mod can be updated` | `新版本可供使用，一个模组可供更新`<br>→ `Windhawk 有新版本，另有 1 个模组可更新` | 点明有新版的是 Windhawk，区别于模组更新。<br>Name Windhawk as the product with a new version to distinguish mod updates. |
| <a id="k47"></a>`tray.NOTIFICATION_UPDATE_APP_MODS`<br>`A new version of Windhawk is available, and %d mods can be updated` | `新版本可供使用，%d个模组可供更新`<br>→ `Windhawk 有新版本，另有 %d 个模组可更新` | 点明有新版的是 Windhawk，区别于模组更新。<br>Name Windhawk as the product with a new version to distinguish mod updates. |
| <a id="k48"></a>`tray.NOTIFICATION_UPDATE_MOD`<br>`One Windhawk mod can be updated` | `一个模组可供更新`<br>→ `有 1 个 Windhawk 模组可更新` | 明确是 Windhawk 模组，用数字显示数量。<br>Name Windhawk mods and show the count numerically. |
| <a id="k49"></a>`tray.NOTIFICATION_UPDATE_MODS`<br>`%d Windhawk mods can be updated` | `%d个模组可供更新`<br>→ `有 %d 个 Windhawk 模组可更新` | 明确是 Windhawk 模组，用数字显示数量。<br>Name Windhawk mods and show the count numerically. |
| <a id="k51"></a>`tray.TASKDLG_TITLE_TASKS_IN_PROGRESS`<br>`Mod tasks in progress` | `模组任务使用中`<br>→ `进行中的模组任务` | 任务正在进行，原译“使用中”易误读为占用。<br>Tasks are in progress. “In use” suggested a busy resource. |
| <a id="k52"></a>`tray.TASKDLG_BUTTON_OPEN_APP`<br>`Open &Windhawk` | `&打开Windhawk`<br>→ `打开 Windhawk(&W)` | 旧标记在汉字前，现按 Open &Windhawk 标出 W。<br>Move the marker from a Chinese character to W as in Open &Windhawk. |
| <a id="k56"></a>`tray.TASKDLG_COLUMN_STATUS`<br>`Status` | `当前状态`<br>→ `状态` | 状态栏标题省去多余的“当前”。<br>Shorten “current status” to “status”. |
| <a id="k57"></a>`tray.TASKDLG_STATUS_PENDING`<br>`Pending...` | `等待中...`<br>→ `等待中…` | 三个句点统一为紧凑的单个省略号。<br>Replace three periods with one compact ellipsis. |
| <a id="k58"></a>`tray.TASKDLG_STATUS_LOADING`<br>`Loading...` | `加载中...`<br>→ `正在加载…` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k61"></a>`tray.TASKDLG_TASK_INITIALIZING`<br>`Initializing...` | `初始化中...`<br>→ `正在初始化…` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k62"></a>`tray.TASKDLG_TASK_LOADING_SYMBOLS`<br>`Loading symbols...` | `加载符号中...`<br>→ `正在加载符号…` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k63"></a>`tray.TASKDLG_TASK_WAITING_FOR_SYMBOLS`<br>`Waiting for symbols...` | `等待符号中...`<br>→ `正在等待符号…` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k64"></a>`tray.TASKDLG_TASK_UNINITIALIZING`<br>`Uninitializing...` | `取消初始化中...`<br>→ `正在反初始化…` | 反初始化是清理阶段，原译像取消初始化。<br>Describe teardown instead of cancellation of initialization. |
| <a id="k65"></a>`tray.TASKDLG_PROCESS_SUSPENDED`<br>`(suspended)` | `(已中止)`<br>→ `（已挂起）` | 挂起仍可能恢复，“中止”暗示终止。<br>Use “suspended” in place of “aborted”. |
| <a id="k66"></a>`tray.TOOLKITDLG_TITLE`<br>`Windhawk toolkit` | `Windhawk Toolkit`<br>→ `Windhawk 工具箱` | 窗口标题与托盘的工具箱名称一致。<br>Match the tray’s Chinese toolkit name. |
| <a id="k67"></a>`tray.TOOLKITDLG_EXPLANATION_CRASH`<br>`System instability was detected, which might be caused by one of the Windhawk mods. Exiting Windhawk or relaunching it in safe mode might help resolve the problem.` | `检测到系统不稳定，这可能是由其中某个模组导致的。退出Windhawk或者在安全模式下重新启动可能有助于解决该问题。`<br>→ `检测到系统不稳定，可能是某个 Windhawk 模组所致。退出 Windhawk 或以安全模式重启可能有助于解决问题。` | 保留原因和处理效果的两层可能性。<br>Keep the qualifications for both the cause and the possible remedy. |
| <a id="k68"></a>`tray.TOOLKITDLG_BUTTON_OPEN`<br>`&Open Windhawk` | `(&O)打开Windhawk`<br>→ `打开 Windhawk(&O)` | 按英文标出的字母后置访问键，方便辨认。<br>Move the English mnemonic to the end so its letter is visible. |
| <a id="k69"></a>`tray.TOOLKITDLG_BUTTON_LOADED_MODS`<br>`Loaded &mods` | `(&M)已加载的模组`<br>→ `已加载的模组(&M)` | 按英文标出的字母后置访问键，方便辨认。<br>Move the English mnemonic to the end so its letter is visible. |
| <a id="k70"></a>`tray.TOOLKITDLG_BUTTON_EXIT`<br>`E&xit Windhawk` | `(&E)退出Windhawk`<br>→ `退出 Windhawk(&X)` | 按现行 E&xit 使用 X，早期英文标在 E 上。<br>Follow the current X in E&xit. Earlier English used E. |
| <a id="k71"></a>`tray.TOOLKITDLG_BUTTON_SAFE_MODE`<br>`&Safe mode` | `(&S)安全模式`<br>→ `安全模式(&S)` | 按英文标出的字母后置访问键，方便辨认。<br>Move the English mnemonic to the end so its letter is visible. |
| <a id="k72"></a>`tray.TOOLKITDLG_BUTTON_CLOSE`<br>`&Close toolkit` | `(&C)关闭Toolkit`<br>→ `关闭工具箱(&C)` | Toolkit 统一译作工具箱，保留访问键。<br>Use the Chinese toolkit name and retain the access key. |
| <a id="k73"></a>`tray.SAFE_MODE_TITLE`<br>`Relaunch in safe mode` | `以安全模式重新启动`<br>→ `以安全模式重启` | 用“重启”统一按钮和结果提示。<br>Use the same concise restart verb in controls and notices. |
| <a id="k74"></a>`tray.SAFE_MODE_TEXT`<br>`Windhawk will be relaunched with all the code injection functionality turned off.` | `Windhawk将重新启动，所有代码注入功能都将被关闭。`<br>→ `Windhawk 将重启，不会执行任何代码注入功能。` | 用“重启”统一按钮和结果提示。<br>Use the same concise restart verb in controls and notices. |
| <a id="k76"></a>`tray.SAFE_MODE_DETECTED_TEXT`<br>`Windows is running in safe mode. Would you like to enable safe mode in Windhawk? All code injection functionality will be turned off.` | `Windows正在安全模式下运行。您是否要在Windhawk中启用安全模式？所有代码注入功能将被关闭。`<br>→ `Windows 正在安全模式下运行。是否也为 Windhawk 启用安全模式？这会关闭所有代码注入功能。` | 区分 Windows 已处于安全模式与 Windhawk 的待选操作。<br>Distinguish Windows’ current safe mode from the choice for Windhawk. |

[回目录](#index) · [Index](#index)

<a id="sec-3"></a>

## 03　通用操作与日志 / Common actions and logs

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k77"></a>`app.general.status.loading`<br>`Loading...` | `加载中...`<br>→ `正在加载…` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k78"></a>`app.general.status.loadingFailed`<br>`Loading failed, please check your internet connection` | `加载失败，请检查您的网络连接`<br>→ `加载失败，请检查网络连接` | 省去可由上下文确定的称呼，缩短提示。<br>Omit redundant direct address in a compact prompt. |
| <a id="k80"></a>`app.general.status.loadingFailedSubtitle`<br>`Please check your internet connection and try again` | `请检查您的网络连接并重试`<br>→ `请检查网络连接后重试` | 省去可由上下文确定的称呼，缩短提示。<br>Omit redundant direct address in a compact prompt. |
| <a id="k81"></a>`app.general.status.tryAgain`<br>`Try again` | `请重试`<br>→ `重试` | 按钮用简短动词表达操作。<br>Use a shorter action label. |
| <a id="k82"></a>`app.general.status.updating`<br>`Updating...` | `更新中...`<br>→ `正在更新…` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k83"></a>`app.general.status.installing`<br>`Installing...` | `安装中...`<br>→ `正在安装…` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k84"></a>`app.general.status.compiling`<br>`Compiling...` | `编译中...`<br>→ `正在编译…` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k86"></a>`app.general.status.loggingEnabled`<br>`Debug logging is enabled` | `调试日志已启用`<br>→ `已启用调试日志` | 先交代已启用，再给出日志类型。<br>Lead with enabled status and name the log type. |
| <a id="k96"></a>`app.general.modAuthor.title`<br>`Mod author` | `模组开发者`<br>→ `模组作者` | 按 author 译作作者，与模组详情一致。<br>Use “author” instead of “developer” to match mod details. |
| <a id="k98"></a>`app.general.modAuthor.github`<br>`GitHub` | `GitHub主页`<br>→ `GitHub` | 名称后去掉原文没有的“主页”。<br>Drop “homepage” after the platform name. |
| <a id="k99"></a>`app.general.modAuthor.twitter`<br>`X (Twitter)` | `X (Twitter)主页`<br>→ `X (Twitter)` | 名称后去掉原文没有的“主页”。<br>Drop “homepage” after the platform name. |
| <a id="k101"></a>`app.appHeader.home`<br>`Home` | `主页`<br>→ `首页` | 应用导航统一称首页。<br>Use the standard home screen label. |

[回目录](#index) · [Index](#index)

<a id="sec-4"></a>

## 04　模组操作 / Mod actions

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k111"></a>`app.mod.updateAvailable`<br>`Update available` | `更新可用`<br>→ `有可用更新` | 采用自然的中文语序提示有可用更新。<br>Use natural Chinese word order for update availability. |
| <a id="k120"></a>`app.mod.fork`<br>`Fork` | `克隆`<br>→ `创建副本` | 从“克隆”改为“创建副本”，点明生成独立模组。<br>Replace “clone” with “create a copy” to describe the independent mod. |
| <a id="k122"></a>`app.mod.removeConfirm`<br>`Are you sure you want to remove this mod?` | `您确定要移除此模组吗？`<br>→ `确定要移除此模组吗？` | 省去可由上下文确定的称呼，缩短提示。<br>Omit redundant direct address in a compact prompt. |
| <a id="k123"></a>`app.mod.removeConfirmOk`<br>`Remove mod` | `确认移除`<br>→ `移除模组` | 按钮直接点明移除对象。<br>Name the mod on the removal button. |
| <a id="k126"></a>`app.mod.editedLocally`<br>`Mod was edited locally` | `模组已在本地编辑`<br>→ `模组已在本地修改` | 用“修改”描述模组已有本地改动。<br>Describe the mod as modified locally. |
| <a id="k127"></a>`app.mod.external`<br>`External mod: not reviewed. Use at your own risk.` | ∅<br>→ `外部模组未经审核。使用时需自行承担风险。` | 补明未经审核和风险自担。<br>Supply the missing review status and risk notice. |
| <a id="k128"></a>`app.mod.noDescription`<br>`(no description)` | `（无描述）`<br>→ `（暂无描述）` | 按当前模组的内容说明空状态。<br>Describe the empty state for this mod. |
| <a id="k129"></a>`app.mod.users_other`<br>`{{formattedCount}} users` | `{{formattedCount}} 用户`<br>→ `{{formattedCount}} 位用户` | 给用户人数补量词。<br>Add the Chinese classifier for people. |

[回目录](#index) · [Index](#index)

<a id="sec-5"></a>

## 05　评价与回复 / Reviews and replies

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k136"></a>`app.mod.reviews.write`<br>`Write a review` | `撰写评价`<br>→ `写评价` | 按钮用简短动词表达操作。<br>Use a shorter action label. |
| <a id="k138"></a>`app.mod.reviews.collapse`<br>`Collapse the review by {{name}}` | `折叠 {{name}} 的评价`<br>→ `收起 {{name}} 的评价` | 与“展开”配对使用“收起”。<br>Use the matching counterpart to “expand”. |
| <a id="k141"></a>`app.mod.reviews.voted`<br>`You found this helpful` | `你认为这条评价有帮助`<br>→ `您认为这条评价有帮助` | 统一使用“您”，明确提示面向当前用户。<br>Use consistent polite address for the current user. |
| <a id="k146"></a>`app.mod.reviews.sort.top`<br>`Top` | `最有帮助`<br>→ `获票最多` | 将主观的“最有帮助”改为按得票排序。<br>Replace “most helpful” with a vote-based ranking. |
| <a id="k148"></a>`app.mod.reviews.form.name`<br>`Name` | `名称`<br>→ `署名` | 表单需要公开署名，字段和校验消息一起改。<br>Use “byline” for the public name in the field and validation messages. |
| <a id="k149"></a>`app.mod.reviews.form.email`<br>`Email` | `电子邮件`<br>→ `电子邮箱` | 字段与校验统一指向邮箱地址。<br>Use consistent terms for the email address and its validation. |
| <a id="k153"></a>`app.mod.reviews.form.nameRequired`<br>`Please enter your name` | `请输入你的名称`<br>→ `请填写您的署名` | “名称”改为“署名”，与评价表单字段同名。<br>Replace “name” with “byline” to match the review form. |
| <a id="k154"></a>`app.mod.reviews.form.nameTooLong`<br>`The name is too long` | `名称过长`<br>→ `署名过长` | “名称”改为“署名”，与评价表单字段同名。<br>Replace “name” with “byline” to match the review form. |
| <a id="k155"></a>`app.mod.reviews.form.emailInvalid`<br>`Please enter a valid email address` | `请输入有效的电子邮件地址`<br>→ `请输入有效的电子邮箱地址` | 字段与校验统一指向邮箱地址。<br>Use consistent terms for the email address and its validation. |
| <a id="k156"></a>`app.mod.reviews.form.review.purpose`<br>`Share your experience with the mod to help others decide whether to install it. Found a bug or have an idea for a feature? Please <0>open an issue on GitHub</0> instead.` | `分享你使用此模组的体验，帮助其他人决定是否安装。发现问题或有功能建议？请<0>在 GitHub 上提交议题</0>。`<br>→ `分享您使用此模组的体验，帮助他人决定是否安装。发现问题或有功能建议？请改为<0>在 GitHub 上提交 Issue</0>。` | 还原 GitHub 界面的 Issue，用“改为”说明反馈渠道。<br>Match GitHub’s Issue label and restore “instead” to redirect feedback. |
| <a id="k158"></a>`app.mod.reviews.form.review.version`<br>`Reviewing version {{version}}` | `评价版本 {{version}}`<br>→ `正在评价的版本：{{version}}` | 将“评价版本”明确为正在评价的版本。<br>Clarify that the version is the one under review. |
| <a id="k159"></a>`app.mod.reviews.form.review.posted`<br>`Thanks - your review will appear once it has been reviewed` | `感谢你的评价，审核通过后将公开显示`<br>→ `感谢您的评价！评价将在审核通过后显示` | 统一使用“您”，明确提示面向当前用户。<br>Use consistent polite address for the current user. |
| <a id="k162"></a>`app.mod.reviews.form.review.contentTooShort`<br>`Please add more details to make the review more helpful, or instead rate the mod or vote for a review you agree with` | `请补充使用细节，也可以给模组评分，或为你认同的评价投票`<br>→ `请补充细节，让评价更有帮助。您也可以直接为模组评分，或为您认同的评价投票。` | 先说明补充细节的用途，再列其他操作。<br>Explain why details help before listing alternative actions. |
| <a id="k164"></a>`app.mod.reviews.form.review.contentInvalid`<br>`The review contains characters that cannot be posted` | `评价包含无法发布的字符`<br>→ `评价中含有不允许发布的字符` | 说明字符受发布规则限制。<br>Identify characters disallowed by posting rules. |
| <a id="k166"></a>`app.mod.reviews.form.reply.version`<br>`Replying with version {{version}} installed` | `使用已安装的版本 {{version}} 回复`<br>→ `回复将附带当前安装的版本号：{{version}}` | 写明回复会附带回复者当前安装的版本号，避免把它当成原评价的版本。<br>The reply includes the replier’s currently installed version, which may differ from the version reviewed. |
| <a id="k167"></a>`app.mod.reviews.form.reply.posted`<br>`Thanks - your reply will appear once it has been reviewed` | `感谢你的回复，审核通过后将公开显示`<br>→ `感谢您的回复！回复将在审核通过后显示` | 统一使用“您”，明确提示面向当前用户。<br>Use consistent polite address for the current user. |
| <a id="k170"></a>`app.mod.reviews.form.reply.contentTooShort`<br>`Please add more details to make the reply more helpful, or instead vote for the review if you agree with it` | `请补充回复内容。如果你认同这条评价，也可以为它投票`<br>→ `请补充细节，让回复更有帮助。如果您认同这条评价，也可以直接为它投票。` | 先说明补充细节的用途，再列其他操作。<br>Explain why details help before listing alternative actions. |
| <a id="k172"></a>`app.mod.reviews.form.reply.contentInvalid`<br>`The reply contains characters that cannot be posted` | `回复包含无法发布的字符`<br>→ `回复中含有不允许发布的字符` | 说明字符受发布规则限制。<br>Identify characters disallowed by posting rules. |

[回目录](#index) · [Index](#index)

<a id="sec-6"></a>

## 06　模组状态 / Mod status

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k174"></a>`app.mod.loggingEnabledInAdvancedTab`<br>`Debug logging is enabled in the mod's advanced tab` | `已在模组的高级选项卡中启用调试日志`<br>→ `此模组的“高级”选项卡中已启用调试日志` | 用引号标明“高级”是选项卡名称。<br>Quote Advanced as a tab label. |
| <a id="k175"></a>`app.mod.sourceHashMismatch`<br>`The downloaded code doesn't match the version listed for this mod. The author might have updated or removed it.` | ∅<br>→ `下载的代码与此模组所列的版本不符。作者可能已更新或移除了该版本。` | 补明下载代码与所列版本不符及可能原因。<br>Explain the code mismatch and its possible causes. |
| <a id="k176"></a>`app.mod.nuked.badge`<br>`Disabled by the catalog` | `已被模组目录禁用`<br>→ `已被模组库禁用` | 将“目录”统一为来源筛选中的“模组库”。<br>Replace “directory” with the catalog label used in filters. |
| <a id="k177"></a>`app.mod.nuked.title`<br>`Disabled by the Windhawk mod catalog` | `已被 Windhawk 模组目录禁用`<br>→ `已被 Windhawk 模组库禁用` | 将“目录”统一为来源筛选中的“模组库”。<br>Replace “directory” with the catalog label used in filters. |
| <a id="k178"></a>`app.mod.nuked.versionUnavailable`<br>`This version of the mod was disabled and can't be viewed.` | ∅<br>→ `此版本的模组已被禁用，无法查看。` | 说明被禁用的是这个模组版本。<br>Identify the disabled mod version. |
| <a id="k179"></a>`app.mod.nuked.restoredByUpdate`<br>`Updating to the latest version restores the mod.` | `更新至最新版本即可恢复模组。`<br>→ `更新到最新版本即可恢复使用此模组。` | 用日常说法说明更新后可以恢复使用。<br>Use plainer wording for recovery after an update. |

[回目录](#index) · [Index](#index)

<a id="sec-7"></a>

## 07　模组详情与版本 / Mod details and versions

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k183"></a>`app.modDetails.header.loading`<br>`loading...` | `加载中...`<br>→ `正在加载…` | 统一进行状态为“正在…”并使用单个省略号。<br>Use a consistent in-progress verb and a single ellipsis. |
| <a id="k189"></a>`app.modDetails.header.lastUpdated`<br>`Last updated` | `最后更新`<br>→ `上次更新` | “上次”指最近一次更新，避免暗示最终版本。<br>Use “most recent” to avoid suggesting a final update. |
| <a id="k190"></a>`app.modDetails.header.processes.all`<br>`All processes` | `全部进程`<br>→ `所有进程` | 统一进程范围表达，分清包含项与例外。<br>Use consistent process scope wording and separate exceptions. |
| <a id="k191"></a>`app.modDetails.header.processes.allBut`<br>`All but {{list}}` | `全部进程，除了{{list}}`<br>→ `除 {{list}} 外的所有进程` | 统一进程范围表达，分清包含项与例外。<br>Use consistent process scope wording and separate exceptions. |
| <a id="k192"></a>`app.modDetails.header.processes.except`<br>`{{included}} except {{excluded}}` | `{{included}}除了{{excluded}}`<br>→ `{{included}}（不含 {{excluded}}）` | 统一进程范围表达，分清包含项与例外。<br>Use consistent process scope wording and separate exceptions. |
| <a id="k194"></a>`app.modDetails.header.processes.tooltip.excluded`<br>`Excluded` | `不包括`<br>→ `排除项` | 将“不包括”改为列表标题“排除项”。<br>Change the verb “does not include” to the list heading “Exclusions”. |
| <a id="k195"></a>`app.modDetails.header.processes.tooltip.customListsNote`<br>`Custom process inclusion/exclusion lists were defined for this mod in the Advanced tab` | `已在“高级”选项卡中为此模组定义了自定义进程包含/排除列表`<br>→ `已为此模组自定义进程包含列表或排除列表（在“高级”选项卡中设置）` | 先说明生效规则，末尾括注设置位置。<br>State the active rule first and put the settings location last. |
| <a id="k196"></a>`app.modDetails.header.processes.tooltip.patternsMatchCriticalSystemProcessesNote`<br>`Inclusion list patterns are considered for critical system processes for this mod (set in the Advanced tab)` | `包含列表模式将应用于此模组的关键系统进程（在“高级”选项卡中设置）`<br>→ `此模组也会用包含列表中的通配符匹配关键系统进程（在“高级”选项卡中设置）` | 原译像是模组拥有系统进程，现明确通配符会匹配这些进程。<br>Replace “the mod’s critical system processes” with a rule about wildcard matching. |
| <a id="k198"></a>`app.modDetails.userConfig.tooltip`<br>`The settings and configuration shown for this mod apply only to the current user: {{userName}}` | `此模组显示的设置和配置仅适用于当前用户 {{userName}}`<br>→ `此处显示的模组设置和配置仅适用于当前用户：{{userName}}` | 用冒号引出适用的用户名。<br>Introduce the affected user name with a colon. |
| <a id="k201"></a>`app.modDetails.version.preRelease`<br>`pre-release` | `预览版`<br>→ `预发布版` | 预发布版覆盖范围比预览版更广。<br>Use the broader release term “pre-release” instead of “preview”. |
| <a id="k204"></a>`app.modDetails.updates.disableAll`<br>`Never offer updates` | `不再提示更新`<br>→ `不再主动提供更新` | “提示”容易理解为通知，改为停止主动提供更新。<br>Replace “stop notifying” with “stop offering updates” for this mod. |
| <a id="k207"></a>`app.modDetails.details.noData`<br>`Mod details are missing.` | `无详情`<br>→ `暂无模组详情。` | 按当前模组的内容说明空状态。<br>Describe the empty state for this mod. |

[回目录](#index) · [Index](#index)

<a id="sec-8"></a>

## 08　模组设置 / Mod settings

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k214"></a>`app.modDetails.settings.noData`<br>`No mod settings are available.` | `当前模组无设置。`<br>→ `此模组没有可用的设置。` | 按当前模组的内容说明空状态。<br>Describe the empty state for this mod. |
| <a id="k215"></a>`app.modDetails.settings.saveButton`<br>`Save settings` | `保存`<br>→ `保存设置` | 写明保存对象是设置。<br>Specify that Save applies to settings. |
| <a id="k218"></a>`app.modDetails.settings.browseFile`<br>`Browse for a file` | `浏览文件`<br>→ `选择文件` | 以选择结果命名文件和文件夹按钮。<br>Label the action by the file or folder being selected. |
| <a id="k219"></a>`app.modDetails.settings.browseFolder`<br>`Browse for a folder` | `浏览文件夹`<br>→ `选择文件夹` | 以选择结果命名文件和文件夹按钮。<br>Label the action by the file or folder being selected. |
| <a id="k220"></a>`app.modDetails.settings.colorExpected`<br>`Enter a color as {{layout}}, or leave it empty` | ∅<br>→ `请按 {{layout}} 格式输入颜色值，或留空` | 补齐允许留空的条件和非空时的格式要求。<br>Supply both the empty option and the format for a supplied value. |
| <a id="k221"></a>`app.modDetails.settings.pathExpected`<br>`Enter an absolute path, or leave it empty` | ∅<br>→ `请输入绝对路径，或留空` | 补齐允许留空的条件和非空时的格式要求。<br>Supply both the empty option and the format for a supplied value. |
| <a id="k222"></a>`app.modDetails.settings.integerExpected`<br>`Enter a whole number from {{min}} to {{max}}` | ∅<br>→ `请输入 {{min}} 到 {{max}} 之间的整数` | 保留上下限，区分整数与一般数值。<br>Give both bounds and distinguish integers from numbers. |
| <a id="k223"></a>`app.modDetails.settings.numberExpected`<br>`Enter a number` | ∅<br>→ `请输入数字` | 补上输入须为数字的提示。<br>Supply the missing numeric input prompt. |
| <a id="k224"></a>`app.modDetails.settings.numberExpectedBetween`<br>`Enter a number from {{min}} to {{max}}` | ∅<br>→ `请输入 {{min}} 到 {{max}} 之间的数值` | 保留上下限，区分整数与一般数值。<br>Give both bounds and distinguish integers from numbers. |
| <a id="k225"></a>`app.modDetails.settings.numberExpectedAtLeast`<br>`Enter a number of at least {{min}}` | ∅<br>→ `请输入不小于 {{min}} 的数值` | 明确最小值本身可以取到。<br>Include the lower endpoint explicitly. |
| <a id="k226"></a>`app.modDetails.settings.numberExpectedAtMost`<br>`Enter a number of at most {{max}}` | ∅<br>→ `请输入不大于 {{max}} 的数值` | 明确最大值本身可以取到。<br>Include the upper endpoint explicitly. |
| <a id="k233"></a>`app.modDetails.settings.hotkeyStoredAs`<br>`Stored as` | `保存格式`<br>→ `存储为` | 下方展示存储值，用“存储为”引出。<br>Introduce the stored representation shown below. |
| <a id="k234"></a>`app.modDetails.settings.hotkeyNotRecorded`<br>`Not a recorded shortcut` | `快捷键未通过录制设置`<br>→ `当前值不符合快捷键的存储格式` | 从推断录入方式改为说明当前值的格式。<br>Describe the current value’s format instead of inferring how it was entered. |
| <a id="k235"></a>`app.modDetails.settings.hotkeyCaptureUnavailable`<br>`The shortcut cannot be recorded. Please set it manually.` | `无法录制此快捷键，请手动设置。`<br>→ `无法记录快捷键，请手动设置。` | 记录失败时提示改用手动设置。<br>Direct the user to manual entry when capture fails. |
| <a id="k236"></a>`app.modDetails.settings.arrayItemAdd`<br>`Add new item` | `增加新的条目`<br>→ `添加新项` | 按钮用简短动词表达操作。<br>Use a shorter action label. |
| <a id="k237"></a>`app.modDetails.settings.arrayItemMoveUp`<br>`Move item up` | `上移条目`<br>→ `上移此项` | 限定操作对象为当前项。<br>Identify the current item as the target. |
| <a id="k238"></a>`app.modDetails.settings.arrayItemMoveDown`<br>`Move item down` | `下移条目`<br>→ `下移此项` | 限定操作对象为当前项。<br>Identify the current item as the target. |
| <a id="k239"></a>`app.modDetails.settings.arrayItemRemove`<br>`Remove item` | `移除条目`<br>→ `移除此项` | 限定操作对象为当前项。<br>Identify the current item as the target. |
| <a id="k240"></a>`app.modDetails.settings.arrayItemCollapse`<br>`Collapse item {{number}}` | `折叠第 {{number}} 项`<br>→ `收起第 {{number}} 项` | 与“展开”配对使用“收起”。<br>Use the matching counterpart to “expand”. |
| <a id="k243"></a>`app.modDetails.settings.arrayItemsRemoveAll`<br>`Remove all items` | `清除全部条目`<br>→ `移除所有项` | 按钮与确认框都说明移除所有项。<br>Match the remove-all action in the button and confirmation. |
| <a id="k244"></a>`app.modDetails.settings.arrayItemsRemoveAllConfirm`<br>`Are you sure you want to remove all items of this setting?` | `确定要清除这项设置的全部条目吗？`<br>→ `确定要移除此设置中的所有项吗？` | 按钮与确认框都说明移除所有项。<br>Match the remove-all action in the button and confirmation. |

[回目录](#index) · [Index](#index)

<a id="sec-9"></a>

## 09　设置校验与预览 / Validation and preview

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k250"></a>`app.modDetails.settings.resetToDefaultValue`<br>`Reset to default: {{value}}` | `恢复默认值（{{value}}）`<br>→ `恢复默认值：{{value}}` | 用冒号引出恢复后的具体值。<br>Introduce the resulting default value with a colon. |
| <a id="k252"></a>`app.modDetails.settings.resetToDefaultValueOf`<br>`Reset {{name}} to default: {{value}}` | `恢复 {{name}} 的默认值（{{value}}）`<br>→ `恢复 {{name}} 的默认值：{{value}}` | 用冒号引出恢复后的具体值。<br>Introduce the resulting default value with a colon. |
| <a id="k255"></a>`app.modDetails.settings.yamlMode`<br>`Textual mode` | `文本模式`<br>→ `纯文本模式` | “文本模式”补出“纯”，明确按纯文本编辑。<br>Expand “text mode” to “plain text mode”. |
| <a id="k257"></a>`app.modDetails.settings.yamlInvalid`<br>`Invalid YAML format` | `无效的 YAML 格式`<br>→ `YAML 格式无效` | 先定位数据或键名，再说明校验错误。<br>Name the data or key before describing the validation failure. |
| <a id="k259"></a>`app.modDetails.settings.yamlInvalidKey`<br>`Invalid key in YAML: '{{key}}' is not a valid setting` | `YAML 中的键无效：'{{key}}' 不是有效的设置项`<br>→ `YAML 键名无效：“{{key}}”不是有效的设置项` | 先定位数据或键名，再说明校验错误。<br>Name the data or key before describing the validation failure. |
| <a id="k260"></a>`app.modDetails.settings.yamlTypeMismatch`<br>`Type mismatch for '{{key}}': expected {{expected}}, but got {{actual}}` | `'{{key}}' 类型不匹配：预期 {{expected}}，但得到 {{actual}}`<br>→ `“{{key}}”的类型不匹配：应为 {{expected}}，实际为 {{actual}}` | 先定位数据或键名，再说明校验错误。<br>Name the data or key before describing the validation failure. |
| <a id="k261"></a>`app.modDetails.settings.yamlExpectedBoolean`<br>`{{val1}}, {{val2}}, {{val3}} or {{val4}}` | ∅<br>→ `{{val1}}、{{val2}}、{{val3}} 或 {{val4}}` | 补齐四个备选值及“或”的关系。<br>List all four alternatives with an explicit “or”. |
| <a id="k262"></a>`app.modDetails.settings.yamlExpectedInt32`<br>`32-bit integer` | ∅<br>→ `32 位整数` | 保留整数的 32 位限制。<br>Preserve the 32-bit integer requirement. |
| <a id="k263"></a>`app.modDetails.settings.yamlExpectedIntegerBetween`<br>`integer between {{min}} and {{max}}` | ∅<br>→ `{{min}} 到 {{max}} 之间的整数` | 保留上下限，区分整数与一般数值。<br>Give both bounds and distinguish integers from numbers. |
| <a id="k264"></a>`app.modDetails.settings.yamlExpectedIntegerAtLeast`<br>`integer at least {{min}}` | ∅<br>→ `不小于 {{min}} 的整数` | 明确最小值本身可以取到。<br>Include the lower endpoint explicitly. |
| <a id="k265"></a>`app.modDetails.settings.yamlExpectedIntegerAtMost`<br>`integer at most {{max}}` | ∅<br>→ `不大于 {{max}} 的整数` | 明确最大值本身可以取到。<br>Include the upper endpoint explicitly. |
| <a id="k266"></a>`app.modDetails.settings.yamlExpectedNumberBetween`<br>`number between {{min}} and {{max}}` | ∅<br>→ `{{min}} 到 {{max}} 之间的数值` | 保留上下限，区分整数与一般数值。<br>Give both bounds and distinguish integers from numbers. |
| <a id="k267"></a>`app.modDetails.settings.yamlExpectedNumberAtLeast`<br>`number at least {{min}}` | ∅<br>→ `不小于 {{min}} 的数值` | 明确最小值本身可以取到。<br>Include the lower endpoint explicitly. |
| <a id="k268"></a>`app.modDetails.settings.yamlExpectedNumberAtMost`<br>`number at most {{max}}` | ∅<br>→ `不大于 {{max}} 的数值` | 明确最大值本身可以取到。<br>Include the upper endpoint explicitly. |
| <a id="k269"></a>`app.modDetails.settings.yamlExpectedColor`<br>`empty or a {{layout}} color` | ∅<br>→ `空字符串或 {{layout}} 格式的颜色值` | 区分普通表单的“留空”与 YAML 空字符串。格式报错会用引号显示收到的值。<br>Distinguish a blank form field from a YAML empty string. The validation error quotes the value it received. |
| <a id="k270"></a>`app.modDetails.settings.yamlExpectedPath`<br>`empty or an absolute path` | ∅<br>→ `空字符串或绝对路径` | 空字符串可以清除路径。只写键名与冒号会得到 null，并先触发类型检查。<br>An empty string clears the path. A key followed by a colon and no value produces null and fails the earlier type check. |
| <a id="k271"></a>`app.modDetails.settings.unsavedChangesTitle`<br>`Unsaved settings` | `未保存的设置`<br>→ `设置尚未保存` | 先提示设置尚未保存，再由用户决定操作。<br>Present unsaved settings as the current state before a decision. |
| <a id="k272"></a>`app.modDetails.settings.unsavedChangesMessage`<br>`You have unsaved settings changes. Are you sure you want to discard them?` | `您有未保存的设置更改。确定要放弃它们吗？`<br>→ `设置更改尚未保存。确定要放弃这些更改吗？` | 先提示设置尚未保存，再由用户决定操作。<br>Present unsaved settings as the current state before a decision. |
| <a id="k275"></a>`app.modDetails.settings.readOnlyPreview`<br>`This is a preview of the mod's settings. Install the mod to configure settings.` | `正在预览模组设置，安装模组以进行配置。`<br>→ `此处仅供预览模组设置。安装模组后即可修改设置。` | 把预览限制与安装后的操作分开。<br>Separate preview limitations from actions after installation. |
| <a id="k279"></a>`app.modDetails.settings.collapse`<br>`Collapse` | `折叠`<br>→ `收起` | 与“展开”配对使用“收起”。<br>Use the matching counterpart to “expand”. |
| <a id="k281"></a>`app.modDetails.settings.collapseSetting`<br>`Collapse {{name}}` | `折叠 {{name}}`<br>→ `收起 {{name}}` | 与“展开”配对使用“收起”。<br>Use the matching counterpart to “expand”. |

[回目录](#index) · [Index](#index)

<a id="sec-10"></a>

## 10　源代码与更新日志 / Code and history

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k285"></a>`app.modDetails.code.noData`<br>`Mod source is missing.` | `无源代码`<br>→ `缺少模组源代码。` | 说明缺少的是模组源代码。<br>Identify the missing mod source. |
| <a id="k286"></a>`app.modDetails.code.collapseExtra`<br>`Collapse readme and settings` | `折叠README和设置`<br>→ `收起 README 和设置` | 用“收起”统一同类控件，保留 README 标识。<br>Match other collapse controls with 收起 and keep README intact. |
| <a id="k290"></a>`app.modDetails.code.editor.next`<br>`Next` | `下一个`<br>→ `下一处` | 按匹配位置导航，用“处”作量词。<br>Use the classifier for navigation between matches. |
| <a id="k291"></a>`app.modDetails.code.editor.previous`<br>`Previous` | `上一个`<br>→ `上一处` | 按匹配位置导航，用“处”作量词。<br>Use the classifier for navigation between matches. |
| <a id="k302"></a>`app.modDetails.changelog.loadingFailed`<br>`Failed to load changelog. <0>Click here</0> to view it on GitHub.` | `无法加载更新日志。<0>点击此处</0>访问Github。`<br>→ `无法加载更新日志。<0>点击此处</0>在 GitHub 上查看。` | 修正 GitHub 拼写并说明链接用于查看日志。<br>Correct GitHub capitalization and explain where to view the log. |
| <a id="k303"></a>`app.modDetails.changelog.olderEntries`<br>`Older entries` | `更早的记录`<br>→ `更早的更新记录` | 明确较早记录指更新记录。<br>Identify older entries as changes. |

[回目录](#index) · [Index](#index)

<a id="sec-11"></a>

## 11　模组高级设置 / Advanced mod settings

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k304"></a>`app.modDetails.advanced.title`<br>`Advanced` | `高级设置`<br>→ `高级` | “高级设置”缩为“高级”，与其他页面引用的选项卡名对应。<br>Shorten “Advanced settings” to “Advanced” to match tab references. |
| <a id="k306"></a>`app.modDetails.advanced.debugLogging.description`<br>`Can be useful for troubleshooting issues with the mod.` | `可以帮我们迅速定位模组存在的问题。`<br>→ `可用于排查模组问题。` | 去掉“迅速”的额外承诺，保留排查用途。<br>Remove the added promise of speed and keep the troubleshooting purpose. |
| <a id="k307"></a>`app.modDetails.advanced.debugLogging.none`<br>`None` | `无`<br>→ `关闭` | 日志选项用“关闭”表明停用状态。<br>Use “off” for the disabled logging option. |
| <a id="k309"></a>`app.modDetails.advanced.debugLogging.detailedLogs`<br>`Detailed debug logs` | `调试日志详情`<br>→ `详细调试日志` | 详细程度修饰日志本身。<br>Describe detailed logs instead of details about logs. |
| <a id="k310"></a>`app.modDetails.advanced.debugLogging.showLogButton`<br>`Show log output` | `查看日志`<br>→ `显示日志输出` | 两处操作同样命名为显示日志输出。<br>Use “show log output” for both controls. |
| <a id="k312"></a>`app.modDetails.advanced.modSettings.description`<br>`Easily export or share your mod settings.` | `便捷的导出和分享您的模组设置。`<br>→ `轻松导出或分享模组设置。` | 改用动词短语，保留导出或分享的选择。<br>Use verbs and preserve the choice between export and sharing. |
| <a id="k314"></a>`app.modDetails.advanced.modSettings.loadFormattedButton`<br>`Load formatted` | `格式化后加载`<br>→ `加载（带格式）` | 将带格式标成加载选项，避免推断操作顺序。<br>Label formatted loading without implying a separate formatting step. |
| <a id="k315"></a>`app.modDetails.advanced.modSettings.invalidData`<br>`Invalid JSON data` | `无效的JSON数据`<br>→ `JSON 数据无效` | 先定位数据或键名，再说明校验错误。<br>Name the data or key before describing the validation failure. |
| <a id="k317"></a>`app.modDetails.advanced.customList.descriptionInclusion`<br>`A custom list of additional executable file names/paths that the mod will target. The list is added to the inclusion list that the mod author defined to determine which processes to target. For each process, the mod is loaded if the executable file path matches one of the include entries and doesn't match any exclude entry.` | `模组将作用于此自定义列表中的可执行文件/路径。该列表被添加到模组开发者定义的包含列表中，以确定目标进程。对于每个进程，如果可执行文件/路径匹配一个包含项，而不匹配任何排除项，则加载模组。`<br>→ `在此指定模组还要作用于哪些程序，可填写可执行文件名或路径。列表中的条目会追加到模组作者定义的包含列表中。只有当进程的可执行文件路径匹配至少一个包含项，且不匹配任何排除项时，模组才会加载到该进程中。` | 明确这里补充单个模组的规则。<br>Identify additional rules for this mod. |
| <a id="k319"></a>`app.modDetails.advanced.customList.descriptionExclusion`<br>`A custom list of additional executable file names/paths that the mod will exclude from targeting. The list is added to the exclusion list that the mod author defined to determine which processes to target. For each process, the mod is loaded if the executable file path matches one of the include entries and doesn't match any exclude entry.` | `模组将作用于不在此自定义列表中的可执行文件/路径。该列表被添加到模组开发者定义的包含列表中，以确定目标进程。对于每个进程，如果可执行文件/路径匹配一个包含项，而不匹配任何排除项，则加载模组。`<br>→ `在此指定模组还要排除哪些程序，可填写可执行文件名或路径。列表中的条目会追加到模组作者定义的排除列表中。只有当进程的可执行文件路径匹配至少一个包含项，且不匹配任何排除项时，模组才会加载到该进程中。` | 原译写成追加到包含列表。此处追加到排除列表，指定额外排除的程序。<br>Correct “append to the inclusion list” to “append to the exclusion list” for additional programs to exclude. |
| <a id="k320"></a>`app.modDetails.advanced.customList.processListPlaceholder`<br>`Process names/paths, one per line, for example:` | `进程名称/路径，每行一条内容，例如：`<br>→ `每行填写一个进程名称或路径，例如：` | 两处均先交代每行一个进程名称或路径。<br>Lead both examples with one process name or path per line. |
| <a id="k321"></a>`app.modDetails.advanced.customList.invalidCharactersWarning`<br>`The process list contains invalid characters which will be stripped: {{invalidCharacters}}` | `进程列表包含无效字符，这些字符将会被去除：{{invalidCharacters}}`<br>→ `进程列表中包含以下无效字符，将自动移除：{{invalidCharacters}}` | 统一两处列举无效字符的提示。<br>Introduce the invalid characters consistently in both lists. |
| <a id="k322"></a>`app.modDetails.advanced.includeExcludeCustomOnly.title`<br>`Ignore mod inclusion/exclusion lists` | `忽略模组包含/排除列表`<br>→ `忽略模组自带的包含和排除列表` | 明确忽略的是模组自带的两种列表。<br>Identify both built-in mod lists as the rules to ignore. |
| <a id="k323"></a>`app.modDetails.advanced.includeExcludeCustomOnly.description`<br>`Ignore the mod's process inclusion/exclusion lists and use only the custom lists above.` | `忽略该模组的进程包含/排除列表，仅使用上述自定义列表。`<br>→ `忽略模组自带的进程包含列表和排除列表，仅使用上方的自定义列表。` | 明确忽略的是模组自带的两种列表。<br>Identify both built-in mod lists as the rules to ignore. |
| <a id="k324"></a>`app.modDetails.advanced.patternsMatchCriticalSystemProcesses.title`<br>`Consider inclusion list patterns for critical system processes` | `匹配系统关键进程`<br>→ `允许用包含列表中的通配符匹配关键系统进程` | 原译只说匹配关键进程，补出使用包含列表中的通配符。<br>Expand “match critical processes” to specify wildcards in the inclusion list. |
| <a id="k325"></a>`app.modDetails.advanced.patternsMatchCriticalSystemProcesses.description`<br>`By default, Windhawk only loads mods in critical system processes if the process is included without patterns, e.g. <0>critical.exe</0>, not <0>*</0> or <0>*.exe</0>. For more details about critical system processes, please refer to <1>the documentation</1>.` | `为了安全起见，Windhawk 默认仅在明确指定了系统关键进程名称时（即不使用通配符，如 <0>critical.exe</0> 时）才会在相应的关键进程中加载模组，对于通配符（如 <0>*</0> 或 <0>*.exe</0>）默认是不会匹配到系统关键进程的。有关系统关键进程的详细信息，请参阅 <1>相关文档</1>。`<br>→ `默认情况下，只有在包含列表中直接指定关键系统进程、不使用通配符时，Windhawk 才会在该进程中加载模组。例如，应写成 <0>critical.exe</0>，而不能只写 <0>*</0> 或 <0>*.exe</0>。有关关键系统进程的详细信息，请参阅<1>文档</1>。` | 区分直接指定关键进程和用通配符匹配。<br>Distinguish explicit critical process names from wildcard matches. |
| <a id="k327"></a>`app.modDetails.advanced.userScope.description`<br>`Enable this option to configure the mod's settings, its enabled state and the other options on this tab separately for the current Windows user, without affecting other users.` | `启用后，可为当前 Windows 用户单独调整模组设置、启用状态和此选项卡上的其他选项。`<br>→ `开启后，可为当前 Windows 用户单独配置模组设置、启用状态及此选项卡中的其他选项，不影响其他用户。` | 说明当前用户的独立配置不影响其他用户。<br>Make the isolation of the current user’s configuration explicit. |

[回目录](#index) · [Index](#index)

<a id="sec-12"></a>

## 12　源码对比与版本切换 / Source comparison and switching

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k336"></a>`app.modDetails.changes.title`<br>`Source code changes` | `新版本更新内容`<br>→ `源代码差异` | 英文从版本变化改为代码变化，原译仍指新版内容。<br>English changed from version changes to code changes. Replace the old release summary label with “source code differences”. |
| <a id="k337"></a>`app.modDetails.changes.noData`<br>`The installed version is identical to the selected version.` | `安装的版本与所选版本相同。`<br>→ `已安装版本与所选版本完全相同。` | 补出“完全”，强调两个版本一致。<br>Add “completely” to stress that the versions are identical. |
| <a id="k338"></a>`app.modDetails.changes.splitView`<br>`Split view` | `拆分视图`<br>→ `分栏视图` | 用分栏说明并排对比布局。<br>Describe the side-by-side columns. |
| <a id="k339"></a>`app.modDetails.changes.oldSource`<br>`Installed source code` | `已安装的源代码`<br>→ `已安装版本的源代码` | 按已安装和所选版本标注，选择不表示将安装。<br>Label installed and selected versions without assuming an installation. |
| <a id="k340"></a>`app.modDetails.changes.newSource`<br>`Source code to install` | `待安装的源代码`<br>→ `所选版本的源代码` | 从“待安装”改为“所选”，浏览差异时尚未决定安装。<br>Replace “to be installed” with “selected” because a comparison need not lead to installation. |
| <a id="k341"></a>`app.modDetails.changes.expandLines_other`<br>`Expand {{count}} hidden lines` | `展开{{count}}行隐藏行`<br>→ `展开隐藏的 {{count}} 行` | 说明展开的是隐藏行，分隔数量变量。<br>Identify hidden lines and space the count variable. |
| <a id="k342"></a>`app.modDetails.external.unlisted`<br>`This mod is no longer listed. It keeps running, and is offered no updates.` | ∅<br>→ `此模组已不在外部模组列表中。它仍会运行，但不再提供更新。` | 点明外部模组列表，并说明模组仍会运行、更新停止提供。<br>Name the external mods list and explain that the mod keeps running without further update offers. |
| <a id="k343"></a>`app.modDetails.external.viewSubmission`<br>`View the submission on GitHub` | ∅<br>→ `在 GitHub 上查看提交内容` | 补齐查看 GitHub 提交内容的链接文字。<br>Supply the link label for viewing the submission on GitHub. |
| <a id="k344"></a>`app.modDetails.external.switchToCatalog`<br>`Switch to the catalog version` | ∅<br>→ `切换到模组库版本` | 说明切换目标是模组库版本。<br>Identify the catalog version as the destination. |
| <a id="k345"></a>`app.modDetails.external.switchTitle`<br>`Switch {{mod}} to the catalog version` | ∅<br>→ `将 {{mod}} 切换到模组库版本` | 说明切换目标是模组库版本。<br>Identify the catalog version as the destination. |
| <a id="k346"></a>`app.modDetails.external.switchNote`<br>`The Windhawk mod catalog now lists this mod. The catalog version will replace the external version, and the mod's settings will be kept.` | ∅<br>→ `Windhawk 模组库现已收录此模组。模组库版本将替换外部版本，并保留模组设置。` | 说明切换目标是模组库版本。<br>Identify the catalog version as the destination. |
| <a id="k347"></a>`app.modDetails.external.switchOk`<br>`Switch` | ∅<br>→ `切换` | 补上确认切换的动作。<br>Supply the switch confirmation action. |
| <a id="k348"></a>`app.modDetails.external.replaceCatalog`<br>`Replace the catalog version` | ∅<br>→ `替换模组库版本` | 点明被替换的是现有模组库版本。<br>Identify the installed catalog version as the one being replaced. |
| <a id="k349"></a>`app.modDetails.external.replaceCatalogNote`<br>`The catalog version of this mod is installed. This version will replace it, and the mod's settings will be kept.` | ∅<br>→ `当前安装的是模组库版本。外部版本将替换当前版本，并保留模组原有设置。` | 当前页面上的外部版本会替换已安装的模组库版本，并保留原有设置。<br>The external version on this page replaces the installed catalog version and keeps the existing settings. |
| <a id="k350"></a>`app.modDetails.external.replaceExternal`<br>`Replace the external version` | ∅<br>→ `替换外部版本` | 点明被替换的是现有外部版本。<br>Identify the installed external version as the one being replaced. |
| <a id="k351"></a>`app.modDetails.external.replaceExternalNote`<br>`The external version of this mod is installed. This version will replace it, and the mod's settings will be kept.` | ∅<br>→ `当前安装的是外部版本。模组库版本将替换当前版本，并保留模组原有设置。` | 当前页面上的模组库版本会替换已安装的外部版本，并保留原有设置。<br>The catalog version on this page replaces the installed external version and keeps the existing settings. |

[回目录](#index) · [Index](#index)

<a id="sec-13"></a>

## 13　批量更新 / Batch update

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k366"></a>`app.modUpdates.doneWithFailuresTitle`<br>`Update finished with issues` | `更新结束，部分操作失败`<br>→ `更新结束，有模组更新失败` | “部分失败”暗示有成功项，新标题也适用于全部失败。<br>“Partial failure” implied some success. The new title covers total failure too. |
| <a id="k369"></a>`app.modUpdates.abortedSubtitle`<br>`The update was canceled after {{done}} of {{total}} mods. The rest were left as they were.` | `更新在处理完 {{done}} 个模组后取消，共 {{total}} 个。其余模组未改动。`<br>→ `更新取消时，已处理 {{done}} 个模组，共 {{total}} 个。其余模组保持不变。` | 先说明取消，以已处理数表达进度。<br>Lead with cancellation and report how many mods were processed. |
| <a id="k371"></a>`app.modUpdates.failedSubtitle`<br>`The update could not be completed. Compiling a mod on this machine needs the development tools, which are not installed. Install them and run the update again.` | `无法完成更新。本机需要安装开发工具才能编译模组。请安装开发工具后重试。`<br>→ `无法完成更新。本机尚未安装开发工具，无法编译模组。请安装开发工具后重试更新操作。` | 将缺少开发工具与无法编译的因果关系写清。<br>Explain that missing tools prevent compilation. |

[回目录](#index) · [Index](#index)

<a id="sec-14"></a>

## 14　选择与分组 / Selection and groups

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k379"></a>`app.modSelection.nothingToEnable`<br>`None of the selected mods can be enabled` | `所选模组中没有可启用的模组`<br>→ `所选模组均无法启用` | 用“均”简明表达所选模组全部受限。<br>Make clear that the limitation applies to every selected mod. |
| <a id="k380"></a>`app.modSelection.nothingToDisable`<br>`None of the selected mods can be disabled` | `所选模组中没有可禁用的模组`<br>→ `所选模组均无法禁用` | 用“均”简明表达所选模组全部受限。<br>Make clear that the limitation applies to every selected mod. |
| <a id="k389"></a>`app.modGroups.nameTaken`<br>`A group with this name already exists` | `此分组名称已存在`<br>→ `已存在同名分组` | 突出冲突的是分组名称。<br>Identify a duplicate group name. |
| <a id="k392"></a>`app.modGroups.collapseGroup`<br>`Collapse {{name}}` | `折叠 {{name}}`<br>→ `收起 {{name}}` | 与“展开”配对使用“收起”。<br>Use the matching counterpart to “expand”. |
| <a id="k393"></a>`app.modGroups.groupActions`<br>`Actions for {{name}}` | `{{name}} 的操作`<br>→ `分组“{{name}}”的操作` | 明确操作对象是具名分组。<br>Identify the named group as the target. |
| <a id="k395"></a>`app.modGroups.empty`<br>`No mods in this group` | `此分组暂无模组`<br>→ `此分组中没有模组` | 直接说明分组内没有模组。<br>State that the group contains no mods. |
| <a id="k402"></a>`app.modGroups.deleteConfirm_other`<br>`Delete this group? {{count}} mods go back to being ungrouped.` | `删除此分组吗？其中的 {{count}} 个模组将移至未分组。`<br>→ `删除此分组吗？其中的 {{count}} 个模组将恢复为未分组状态。` | 说明删除分组后模组回到未分组状态。<br>Explain that mods become ungrouped when their group is deleted. |

[回目录](#index) · [Index](#index)

<a id="sec-15"></a>

## 15　搜索与首页 / Search and home

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k405"></a>`app.modSearch.placeholder`<br>`Search for mods...` | `搜索您想要的模组...`<br>→ `搜索模组…` | 缩短搜索框提示，统一省略号。<br>Shorten the placeholder and standardize the ellipsis. |
| <a id="k406"></a>`app.modSearch.placeholderWithHint`<br>`Search for mods... type '/' to focus` | `搜索您想要的模组... 按 / 键聚焦`<br>→ `搜索模组…（按「/」键进入搜索框）` | 用直角引号突出斜杠键，将“聚焦”写成进入搜索框。<br>Mark the slash with corner brackets and explain that it moves focus into search. |
| <a id="k407"></a>`app.modSearch.autoFocus`<br>`Focus automatically` | ∅<br>→ `搜索框自动获得焦点` | 说明自动获得焦点的对象是搜索框。<br>Identify the search field as the focus target. |
| <a id="k408"></a>`app.modSearch.noResults`<br>`No mods match the current filters` | `没有模组匹配当前的筛选条件`<br>→ `没有符合当前筛选条件的模组` | 用“符合条件”说明筛选后无结果。<br>Describe an empty set of matches for the active filters. |
| <a id="k412"></a>`app.home.filter.updateAvailable`<br>`Mods with update available` | `有可用更新的模组`<br>→ `可更新的模组` | 精简首页模组状态标签。<br>Shorten the mod status label on the home screen. |
| <a id="k415"></a>`app.home.installedMods.noMods`<br>`No mods are installed` | `尚未安装任何模组`<br>→ `未安装任何模组` | 精简首页模组状态标签。<br>Shorten the mod status label on the home screen. |
| <a id="k422"></a>`app.home.featuredMods.noMods`<br>`There are no featured mods that haven't been installed yet` | `尚未安装任何精选模组`<br>→ `没有尚未安装的精选模组` | 原译说一个也没装，实际是没有剩余的未安装精选模组。<br>Reverse the old reading “none installed” to “none left to install” among featured mods. |
| <a id="k423"></a>`app.home.featuredMods.explore`<br>`Explore other mods` | `浏览更多模组`<br>→ `探索其他模组` | 用“探索”对应导航入口。<br>Match the Explore navigation label. |

[回目录](#index) · [Index](#index)

<a id="sec-16"></a>

## 16　探索与筛选 / Discovery and filters

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k424"></a>`app.explore.search.popularAndTopRated`<br>`Popular and top rated` | `高分且热门的模组`<br>→ `热门高分` | 紧凑标签保留热门和高分两个条件。<br>Keep both popularity and high ratings in the compact label. |
| <a id="k425"></a>`app.explore.search.trending`<br>`Trending` | `热门趋势`<br>→ `近期热门` | 用近期热度表达趋势。<br>Express trending as recent popularity. |
| <a id="k426"></a>`app.explore.search.popular`<br>`Popular` | `受欢迎的模组`<br>→ `最受欢迎` | 排序名称明确最高或最新的比较关系。<br>Make the top or latest ordering explicit. |
| <a id="k427"></a>`app.explore.search.topRated`<br>`Top rated` | `高分模组`<br>→ `评分最高` | 排序名称明确最高或最新的比较关系。<br>Make the top or latest ordering explicit. |
| <a id="k428"></a>`app.explore.search.newest`<br>`Newest` | `最新模组`<br>→ `最新发布` | 排序名称明确最高或最新的比较关系。<br>Make the top or latest ordering explicit. |
| <a id="k434"></a>`app.explore.filter.source.title`<br>`Source` | ∅<br>→ `来源` | 补齐来源筛选及模组库、外部模组两个选项。<br>Supply the origin filter and its catalog and external choices. |
| <a id="k435"></a>`app.explore.filter.source.catalog`<br>`Catalog` | ∅<br>→ `模组库` | 补齐来源筛选及模组库、外部模组两个选项。<br>Supply the origin filter and its catalog and external choices. |
| <a id="k436"></a>`app.explore.filter.source.external`<br>`External` | ∅<br>→ `外部模组` | 补齐来源筛选及模组库、外部模组两个选项。<br>Supply the origin filter and its catalog and external choices. |
| <a id="k439"></a>`app.explore.filter.showMore`<br>`Show more...` | `显示更多...`<br>→ `显示更多…` | 三个句点统一为紧凑的单个省略号。<br>Replace three periods with one compact ellipsis. |
| <a id="k441"></a>`app.explore.externalCatalogError`<br>`External mods could not be loaded. Only catalog mods are listed.` | ∅<br>→ `无法加载外部模组。当前仅显示模组库已收录的模组。` | 区分外部列表加载失败与模组库仍可显示。<br>Explain that the catalog remains visible when external mods fail to load. |

[回目录](#index) · [Index](#index)

<a id="sec-17"></a>

## 17　设置 · 常规 / General settings

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k443"></a>`app.settings.language.description`<br>`Select your preferred display language for Windhawk.` | `选择Windhawk首选的显示语言`<br>→ `选择 Windhawk 的显示语言。` | 分隔中文与程序名，便于辨认。<br>Separate the program name from the surrounding Chinese. |
| <a id="k444"></a>`app.settings.language.contribute`<br>`<0>Contribute a new translation</0>.` | `<0>协助我们贡献您的翻译</0>.`<br>→ `<0>参与翻译</0>。` | 邀请新增语言和改进已有译文，并保留原有链接范围。<br>Invite both new languages and improvements to existing translations while keeping the link boundaries. |
| <a id="k445"></a>`app.settings.language.credits`<br>`English translation by <0>John Smith</0>.` | `简体中文翻译由<0>Shifeng Zhao 和 Kevin Wang</0>提供。`<br>→ `简体中文翻译由 <0>Shifeng Zhao、Kevin Wang</0> 和 <1>Huaye Zhao</1> 提供，<2>keflag</2> 也作出了贡献。` | 保留原译者署名，并按维护者方案列入本次译者、感谢 keflag 的贡献。<br>Keep the original translators first and add the current translator and an acknowledgement for keflag, as agreed with the maintainer. |
| <a id="k445-link1"></a>`app.settings.language.creditsLink1`<br>— | —<br>→ `mailto:zhaohuaye54@gmail.com` | 新增本次译者的联系链接。<br>Add the current translator’s contact link. |
| <a id="k445-link2"></a>`app.settings.language.creditsLink2`<br>— | —<br>→ `https://github.com/keflag` | 为 keflag 使用维护者指定的 GitHub 主页链接。<br>Add the GitHub profile link for keflag, as specified by the maintainer. |
| <a id="k448"></a>`app.settings.theme.description`<br>`Choose a light or dark color scheme, or follow the system setting.` | `选择浅色、深色主题，或跟随系统设置。`<br>→ `主题可设为“浅色”“深色”或“跟随系统”。` | 列出界面中的三个主题选项。<br>Use all three theme labels from the UI. |
| <a id="k452"></a>`app.settings.updates.title`<br>`Check for updates` | `检查软件更新`<br>→ `检查更新` | 删除“软件”限定，检查还涵盖已安装模组。<br>Drop the software-only qualifier because the check includes installed mods. |
| <a id="k453"></a>`app.settings.updates.description`<br>`Automatically check for and notify about new versions of Windhawk and installed mods.` | `定期检查最新版本的Windhawk和模组`<br>→ `自动检查 Windhawk 和已安装模组的更新，发现新版本时发出通知。` | 早期英文只说定期检查，新英文还写明自动通知，补回这项行为。<br>The older text described periodic checks. Restore automatic notifications introduced in the revised source. |
| <a id="k454"></a>`app.settings.runAtStartup.title`<br>`Run at startup` | ∅<br>→ `登录时启动` | 明确后台启动的时机是登录 Windows。<br>Specify Windows sign-in as the background startup trigger. |
| <a id="k455"></a>`app.settings.runAtStartup.description`<br>`Start Windhawk in the background when you sign in to Windows. Unlike other options of the portable version, this one is not stored in the Windhawk folder: it creates a shortcut in the Windows Startup folder.` | ∅<br>→ `登录 Windows 时在后台启动 Windhawk。便携版的其他设置都保存在 Windhawk 文件夹中。此选项例外，它会在 Windows 的“启动”文件夹中创建快捷方式。` | 明确后台启动的时机是登录 Windows。<br>Specify Windows sign-in as the background startup trigger. |
| <a id="k456"></a>`app.settings.runAtStartup.replaceTitle`<br>`Replace the startup shortcut?` | ∅<br>→ `替换启动快捷方式？` | 补齐启动快捷方式冲突和替换流程。<br>Supply the startup shortcut conflict and replacement flow. |
| <a id="k457"></a>`app.settings.runAtStartup.replaceDescription`<br>`The Windows Startup folder already has a Windhawk shortcut, and it starts a different file.` | ∅<br>→ `Windows 的“启动”文件夹中已有一个 Windhawk 快捷方式，但它指向的并非当前运行的 Windhawk 程序。` | 补齐启动快捷方式冲突和替换流程。<br>Supply the startup shortcut conflict and replacement flow. |
| <a id="k458"></a>`app.settings.runAtStartup.replaceQuestion`<br>`Replace it with a shortcut that starts this copy of Windhawk?` | ∅<br>→ `要替换该快捷方式，改为启动当前的 Windhawk 吗？` | 补齐启动快捷方式冲突和替换流程。<br>Supply the startup shortcut conflict and replacement flow. |
| <a id="k459"></a>`app.settings.runAtStartup.replaceOk`<br>`Replace` | ∅<br>→ `替换` | 补齐启动快捷方式冲突和替换流程。<br>Supply the startup shortcut conflict and replacement flow. |
| <a id="k460"></a>`app.settings.devMode.title`<br>`Developer mode` | `开发者选项`<br>→ `开发者模式` | 区分开发者模式与开启后显示的操作。<br>Distinguish developer mode from the actions it reveals. |
| <a id="k461"></a>`app.settings.devMode.description`<br>`Show actions for developers, such as creating and modifying mods.` | `为开发者显示的操作，例如创建和修改模组。`<br>→ `开启后，界面上会显示新建、编辑模组等开发选项。` | 区分开发者模式与开启后显示的操作。<br>Distinguish developer mode from the actions it reveals. |
| <a id="k462"></a>`app.settings.showExternalMods.title`<br>`Show external mods (experimental)` | ∅<br>→ `显示外部模组（实验性）` | 补译当前英文新增的实验性标记。<br>Include the experimental qualifier added to the English label. |
| <a id="k463"></a>`app.settings.showExternalMods.description`<br>`Show mods that are waiting for review in the mod catalog.` | ∅<br>→ `在模组列表中显示已提交、正在等待审核的模组。` | 说明外部模组已提交且等待审核。<br>Explain submission and pending review. |
| <a id="k464"></a>`app.settings.showExternalMods.warningTitle`<br>`Show mods that nobody has reviewed?` | ∅<br>→ `是否显示尚无人审核的模组？` | 确认动作是显示尚未审核的模组。<br>Identify showing unreviewed mods as the action being confirmed. |
| <a id="k465"></a>`app.settings.showExternalMods.warningNotReviewed`<br>`External mods are submitted to Windhawk and wait for review. Nobody has reviewed their code.` | ∅<br>→ `外部模组已提交至 Windhawk，正在等待审核。其代码尚无人审核。` | 说明外部模组已提交且等待审核。<br>Explain submission and pending review. |
| <a id="k466"></a>`app.settings.showExternalMods.warningRisk`<br>`A mod runs inside other programs with your rights, and can do anything they can.` | ∅<br>→ `模组会以您的权限在其他程序中运行。模组可以执行这些程序所能执行的全部操作。` | 明确模组以用户权限在其他程序中运行。<br>Explain that mods run inside other programs with the user’s permissions. |
| <a id="k467"></a>`app.settings.showExternalMods.warningResponsibility`<br>`You are responsible for any external mod you install. Install only mods whose authors you trust with your computer.` | ∅<br>→ `您需对自己安装的每个外部模组负责。除非您信任作者并愿意让其代码在您的电脑上运行，否则请勿安装该作者的模组。` | 用“请勿”向用户表达只安装可信作者模组的限制。<br>Use a direct instruction to install only mods from trusted authors. |
| <a id="k468"></a>`app.settings.showExternalMods.warningOk`<br>`Show external mods` | ∅<br>→ `显示外部模组` | 确认动作是显示尚未审核的模组。<br>Identify showing unreviewed mods as the action being confirmed. |

[回目录](#index) · [Index](#index)

<a id="sec-18"></a>

## 18　设置 · 高级 / Advanced app settings

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k471"></a>`app.settings.hideTrayIcon.description`<br>`You will have to disable this option to exit Windhawk.` | `您必须禁用此选项才能退出Windhawk。`<br>→ `如需从托盘退出 Windhawk，请先关闭此选项。` | 明确此限制只适用于从托盘退出。<br>Limit the instruction to exiting through the tray. |
| <a id="k473"></a>`app.settings.alwaysCompileModsLocally.description`<br>`By default, Windhawk downloads precompiled mod binaries from the Windhawk server when available. Enable this option to always compile mods locally instead.` | `默认情况下，Windhawk 会在可用时从 Windhawk 服务器下载预编译的模组二进制文件。启用此选项以始终在本地编译模组。`<br>→ `默认情况下，如果 Windhawk 服务器上有模组的预编译二进制文件，Windhawk 就会下载该文件。开启后，所有模组都将在本地编译。` | 把“可用时”展开为服务器有预编译文件时。<br>Clarify that availability refers to precompiled files on the server. |
| <a id="k474"></a>`app.settings.requireElevation.title`<br>`Require UAC elevation for running Windhawk` | `需要管理员权限（UAC）来运行Windhawk`<br>→ `启动 Windhawk 时要求通过 UAC 提升权限` | 将“需要管理员权限”具体为启动时要求 UAC 提权。<br>Replace “administrator rights required” with the requirement for UAC elevation at startup. |
| <a id="k475"></a>`app.settings.requireElevation.description`<br>`Windhawk requires administrator rights, but for a single-user computer, getting the UAC prompt every time can be annoying, so Windhawk bypasses it. Enable this option to require UAC elevation for running Windhawk.` | `Windhawk需要管理员权限，但当您电脑只有一个账户时，每次都弹出用户账户控制（UAC）或许很影响您的正常使用，所以Windhawk选择绕过它。启用此选项可在运行Windhawk时要求用户账户控制（UAC）提升权限。`<br>→ `Windhawk 需要管理员权限才能运行。在单用户电脑上，每次启动时都弹出用户帐户控制（UAC）提示可能会造成打扰，因此 Windhawk 默认跳过该提示。开启此选项后，启动 Windhawk 时需通过 UAC 提升权限。` | 将“只有一个账户”改为“单用户电脑”，避免把使用环境写成账户数量条件。<br>Replace “only one account” with “single-user computer” to describe the usage context. |
| <a id="k476"></a>`app.settings.dontAutoShowToolkit.title`<br>`Don't automatically show the toolkit dialog` | `禁止自动显示Toolkit窗口。`<br>→ `不自动显示工具箱` | 统一工具箱名称，保留自动显示的触发条件。<br>Align the toolkit name and preserve the automatic display trigger. |
| <a id="k477"></a>`app.settings.dontAutoShowToolkit.description`<br>`By default, Windhawk automatically shows the toolkit dialog when it detects that the taskbar isn't accessible, either due to system instability or for another reason. The toolkit dialog allows you to exit Windhawk, switch to safe mode, and perform other operations. The toolkit dialog can also be shown with the Ctrl+Win+W keyboard shortcut.` | `默认情况下，当Windhawk检测到任务栏无法访问时（可能是由于系统不稳定或其他原因），会自动显示Toolkit窗口。Toolkit窗口允许退出Windhawk，切换到安全模式和进行其他操作。禁用后仍可以使用Ctrl+Win+W键盘快捷键显示Toolkit窗口。`<br>→ `默认情况下，如果 Windhawk 检测到任务栏因系统不稳定或其他原因而无法使用，就会自动打开工具箱。工具箱可用于退出 Windhawk、切换到安全模式等。也可按 Ctrl+Win+W 打开工具箱。` | 统一工具箱名称，保留自动显示的触发条件。<br>Align the toolkit name and preserve the automatic display trigger. |
| <a id="k478"></a>`app.settings.disableToolkitHotkey.title`<br>`Disable the toolkit dialog keyboard shortcut` | `禁用工具箱窗口快捷键`<br>→ `禁用工具箱快捷键` | 去掉“窗口”，明确禁用的是工具箱快捷键。<br>Shorten “toolkit window shortcut” to “toolkit shortcut”. |
| <a id="k479"></a>`app.settings.disableToolkitHotkey.description`<br>`By default, the toolkit dialog can be shown with the Ctrl+Win+W keyboard shortcut. Enable this option to leave the shortcut unregistered, for example if it conflicts with another program.` | `默认按 Ctrl+Win+W 可打开工具箱窗口。启用此选项后将不再注册该快捷键，可用于解决与其他程序的快捷键冲突。`<br>→ `默认可按 Ctrl+Win+W 打开工具箱。开启此选项后，Windhawk 将不再注册该快捷键，可避免与其他程序的快捷键冲突。` | 用工具箱统一称呼，明确控制快捷键注册。<br>Use the toolkit name consistently for the shortcut registration setting. |
| <a id="k480"></a>`app.settings.modInitDialogDelay.title`<br>`Mod initialization dialog delay` | `Mod初始化对话延迟`<br>→ `模组初始化窗口显示延迟` | 原译“对话延迟”指向不明，点明控制窗口何时出现。<br>Clarify that “dialog delay” controls when the progress window appears. |
| <a id="k481"></a>`app.settings.modInitDialogDelay.description`<br>`Number of milliseconds to wait before showing the progress dialog for mod initialization.` | `在显示Mod初始化进度对话框之前需要等待的毫秒数。`<br>→ `从模组开始初始化到显示进度窗口的等待时间，单位为毫秒。` | 交代等待起点为初始化开始，保留毫秒单位。<br>Specify initialization as the start of the wait and keep milliseconds. |
| <a id="k483"></a>`app.settings.moreAdvancedSettings.restartNotice`<br>`Windhawk will be restarted to apply the settings.` | `Windhawk将重启以应用软件设置。`<br>→ `Windhawk 将重启以应用设置。` | 用“重启”统一按钮和结果提示。<br>Use the same concise restart verb in controls and notices. |
| <a id="k484"></a>`app.settings.moreAdvancedSettings.saveButton`<br>`Save and restart Windhawk` | `保存并重启Windhawk`<br>→ `保存并重启 Windhawk` | 分隔中文和相邻的产品名或变量。<br>Separate Chinese from the adjacent name or variable. |
| <a id="k485"></a>`app.settings.moreAdvancedSettings.unsavedChangesTitle`<br>`Unsaved settings` | `有未保存的设置`<br>→ `设置尚未保存` | 先提示设置尚未保存，再由用户决定操作。<br>Present unsaved settings as the current state before a decision. |
| <a id="k489"></a>`app.settings.loggingVerbosity.appLoggingTitle`<br>`Windhawk logging verbosity` | `Windhawk日志等级`<br>→ `Windhawk 日志详细程度` | 分隔中文与程序名，便于辨认。<br>Separate the program name from the surrounding Chinese. |
| <a id="k490"></a>`app.settings.loggingVerbosity.engineLoggingTitle`<br>`Windhawk engine logging verbosity` | `Windhawk引擎的日志等级`<br>→ `Windhawk 引擎日志详细程度` | 分隔中文与程序名，便于辨认。<br>Separate the program name from the surrounding Chinese. |
| <a id="k491"></a>`app.settings.loggingVerbosity.description`<br>`Logs can be viewed with a tool such as DebugView.` | `可以使用DebugView等工具查看日志。`<br>→ `可使用 DebugView 等工具查看日志。` | 分隔中文与程序名，便于辨认。<br>Separate the program name from the surrounding Chinese. |
| <a id="k492"></a>`app.settings.loggingVerbosity.none`<br>`None` | `无`<br>→ `不记录` | 将含糊的“无”写成“不记录”。<br>Replace “none” with “do not log”. |
| <a id="k493"></a>`app.settings.loggingVerbosity.error`<br>`Error` | `错误`<br>→ `仅错误` | 从“错误”改为“仅错误”，说明日志范围。<br>Change “errors” to “errors only” to specify the logging scope. |
| <a id="k494"></a>`app.settings.loggingVerbosity.verbose`<br>`Verbose` | `详细日志信息`<br>→ `详细` | 级别名称缩为“详细”，与相邻选项同样简短。<br>Shorten “detailed log information” to “verbose” for a compact level label. |

[回目录](#index) · [Index](#index)

<a id="sec-19"></a>

## 19　设置 · 进程列表 / Process lists

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k495"></a>`app.settings.processList.titleExclusion`<br>`Process exclusion list` | `排除的进程列表`<br>→ `进程排除列表` | 按功能命名进程列表，与模组设置一致。<br>Name process lists by purpose to match mod settings. |
| <a id="k496"></a>`app.settings.processList.descriptionExclusion`<br>`A list of process names/paths that Windhawk won't inject into. Can be useful for cases when Windhawk isn't compatible with a specific program. Note that adding a process to this list will not only prevent Windhawk from customizing it, but will also prevent Windhawk from intercepting child processes that this process creates. This will cause Windhawk to load mods with a slight delay in such cases.` | `这是一个Windhawk不会注入的进程名称/路径列表。当Windhawk与某个特定程序不兼容时，该列表可能会很有用。需要注意的是，将某个进程添加到这个列表中，不仅会阻止Windhawk对其进行自定义设置，还会阻止Windhawk拦截该进程所创建的子进程。在这种情况下，这将导致Windhawk加载模组时会稍有延迟。`<br>→ `在此填写进程名称或路径，Windhawk 不会向这些进程注入代码。如果某个程序与 Windhawk 不兼容，可将其加入此列表。请注意，模组不会在被排除的进程中生效，Windhawk 也无法拦截该进程创建的子进程，因此在这些子进程中加载模组时会略有延迟。` | 以模组是否生效解释影响，区分子进程的加载延迟。<br>Explain the effect on mods separately from the loading delay in child processes. |
| <a id="k497"></a>`app.settings.processList.descriptionExclusionWiki`<br>`For more details about excluding processes and about the built-in process exclusion lists, please refer to <0>the documentation</0>.` | `如需了解有关排除进程以及内置进程排除列表的更多详细信息，请参阅<0> 相关文档 </0>。`<br>→ `有关如何排除进程及内置进程排除列表的详细信息，请参阅<0>文档</0>。` | 简化进程排除文档的链接引导。<br>Shorten the introduction to process exclusion documentation. |
| <a id="k501"></a>`app.settings.processList.titleInclusion`<br>`Process inclusion list` | `包含的进程列表`<br>→ `进程包含列表` | 按功能命名进程列表，与模组设置一致。<br>Name process lists by purpose to match mod settings. |
| <a id="k502"></a>`app.settings.processList.descriptionInclusion`<br>`A list of process names/paths that Windhawk will inject into, even if they're in the exclusion list.` | `Windhawk将注入的进程名/路径列表，即使它们在排除列表中。`<br>→ `在此填写进程名称或路径。即使这些进程也在排除列表中，Windhawk 仍会向它们注入代码。` | 先说明输入内容，再给出与排除列表重合时的规则。<br>State what to enter before explaining overlapping exclusions. |
| <a id="k503"></a>`app.settings.processList.inclusionWithoutExclusionNotice`<br>`The process inclusion list has no effect with an empty process exclusion list.` | `进程包含列表对于空的进程排除列表无效。`<br>→ `进程排除列表为空时，进程包含列表不起作用。` | 先给排除列表为空的条件，再说明包含列表无效。<br>Lead with the empty exclusion list condition and its effect on inclusion. |
| <a id="k504"></a>`app.settings.processList.inclusionWithoutTotalExclusionNotice`<br>`If you meant to exclude all processes but these, you can set "*" in the process exclusion list.` | `如果您打算排除除这些之外的所有进程，您可以用“*”在进程排除列表中设置。`<br>→ `若要排除其余所有进程，可在进程排除列表中填入“*”。` | 用“其余所有进程”消除连续两个“除”。<br>Use “all other processes” to avoid adjacent exclusion phrases. |
| <a id="k505"></a>`app.settings.processList.processListPlaceholder`<br>`Process names/paths, one per line, for example:` | `进程名/路径，每行一个，例如:`<br>→ `每行填写一个进程名称或路径，例如：` | 两处均先交代每行一个进程名称或路径。<br>Lead both examples with one process name or path per line. |
| <a id="k506"></a>`app.settings.processList.invalidCharactersWarning`<br>`The process list contains invalid characters which will be stripped: {{invalidCharacters}}` | `进程列表中包含无效字符，这些无效字符将会被去除：{{invalidCharacters}}`<br>→ `进程列表中包含以下无效字符，将自动移除：{{invalidCharacters}}` | 统一两处列举无效字符的提示。<br>Introduce the invalid characters consistently in both lists. |

[回目录](#index) · [Index](#index)

<a id="sec-20"></a>

## 20　备份与导出 / Backup and export

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k508"></a>`app.settings.userData.description`<br>`Back up your Windhawk setup - your app settings and your mods with each mod's settings and configuration - to a file, or restore it from one.` | `将 Windhawk 的应用设置、模组以及各模组的设置和配置备份到文件，或从文件还原。`<br>→ `将 Windhawk 的应用设置、模组及各模组的设置和配置备份到文件，或从文件还原。` | 缩短并列项之间的连接词。<br>Shorten the conjunction in the list of backup contents. |
| <a id="k517"></a>`app.settings.userData.noMods`<br>`No mods to include.` | `没有可包含的模组。`<br>→ `没有可选的模组。` | 空状态说明没有模组可选。<br>Describe the lack of selectable mods. |
| <a id="k519"></a>`app.settings.userData.external`<br>`External` | ∅<br>→ `外部` | 用短标签标明外部来源。<br>Supply a compact external origin label. |
| <a id="k520"></a>`app.settings.userData.alreadyInstalled`<br>`Already installed - importing it replaces its current settings and configuration: checked parts take the archive's values, and unchecked parts reset to the mod's defaults.` | `此模组已安装，导入会替换当前设置和配置。勾选的部分使用备份中的值，未勾选的部分恢复为模组默认值。`<br>→ `此模组已安装。导入会覆盖当前的设置和配置。勾选的部分从备份中还原，未勾选的部分重置为模组默认值。` | 并列写明勾选项取备份值、未勾选项重置为默认值。<br>Pair the outcomes explicitly. Checked parts use the backup and unchecked parts reset to defaults. |
| <a id="k522"></a>`app.settings.userData.export.description`<br>`Choose what to include. For each mod, Settings are its adjustable options, and Configuration is its enabled state and advanced options, like custom process inclusion/exclusion lists and debug logging.` | `选择要包含的内容。每个模组的设置是可调选项，配置则包括启用状态、自定义进程包含和排除列表、调试日志等高级选项。`<br>→ `选择要导出的内容。每个模组的“设置”指可调整的选项，“配置”包括启用状态和高级选项，如自定义进程包含列表、排除列表和调试日志。` | 对应导出界面的设置和配置两个字段。<br>Match the two export fields for settings and configuration. |
| <a id="k527"></a>`app.settings.userData.export.warningsTitle`<br>`Some data was skipped` | `部分数据已跳过`<br>→ `已跳过部分数据` | 先显示跳过状态，再说明涉及部分数据。<br>Put the skipped status first and specify that it affects some data. |
| <a id="k528"></a>`app.settings.userData.export.offlineTitle`<br>`Embed source for offline restore` | `包含源码以便离线还原`<br>→ `嵌入源代码以便离线还原` | 用“嵌入”说明源代码随备份保存。<br>Use “embed” to describe storing source inside the archive. |
| <a id="k529"></a>`app.settings.userData.export.offlineDescription`<br>`Include each mod's source in the archive so it restores with no internet connection. Makes a larger file. Local mods are always embedded.` | `在备份中包含各模组的源码，以便离线还原。备份文件会变大，本地模组的源码始终会包含在内。`<br>→ `在备份中嵌入各模组的源代码，方便离线还原。这样会使备份文件变大。无论是否勾选，本地模组的源代码都会嵌入备份。` | 用“嵌入”说明源代码随备份保存。<br>Use “embed” to describe storing source inside the archive. |

[回目录](#index) · [Index](#index)

<a id="sec-21"></a>

## 21　导入与还原 / Import and restore

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k537"></a>`app.settings.userData.import.trustTitle`<br>`Proceed with care` | `请谨慎继续`<br>→ `请谨慎操作` | 两处通用风险提示采用相同措辞。<br>Use the same general caution in both dialogs. |
| <a id="k538"></a>`app.settings.userData.import.trustDescription`<br>`Importing installs and runs every mod in this file on your computer, just like installing them yourself. Malicious mods can damage your computer or violate your privacy, so only import files you trust.` | `导入会在你的电脑上安装并运行此文件中的所有模组，效果与手动安装相同。恶意模组可能损坏设备或侵犯隐私，请仅导入可信的文件。`<br>→ `导入时，所选模组都会在您的电脑上安装并运行，效果与手动安装相同。恶意模组可能会损坏电脑或侵犯您的隐私，请只导入您信任的文件。` | 明确只有所选模组会安装并运行。<br>Specify that the import installs and runs the selected mods. |
| <a id="k540"></a>`app.settings.userData.import.overwriteWarning_other`<br>`{{count}} selected mods are already installed and will be overwritten.` | `有 {{count}} 个所选模组已安装，导入时会覆盖这些模组。`<br>→ `所选模组中有 {{count}} 个已安装，导入时将覆盖这些模组。` | 先限定所选模组，再给出将覆盖的数量。<br>Give the selection scope before the overwrite count. |
| <a id="k541"></a>`app.settings.userData.import.installedUnknownWarning`<br>`Couldn't check which mods are already installed, so some may be overwritten without warning.` | `无法检查哪些模组已安装，部分模组可能直接被覆盖。`<br>→ `无法检查哪些模组已安装，部分模组可能会在没有提示的情况下被覆盖。` | 明确可能在没有提示时覆盖。<br>Make the possibility of overwrite without warning explicit. |
| <a id="k542"></a>`app.settings.userData.import.noPrecompiledTitle`<br>`Compile mods locally` | `在本机编译模组`<br>→ `在本地编译模组` | 与设置页统一使用“在本地编译”。<br>Match the local compilation wording in settings. |
| <a id="k543"></a>`app.settings.userData.import.noPrecompiledDescription`<br>`Compile every mod locally instead of downloading a precompiled build.` | `在本机编译每个模组。`<br>→ `在本地编译所有模组，不下载预编译版本。` | 与设置页统一使用“在本地编译”。<br>Match the local compilation wording in settings. |
| <a id="k545"></a>`app.settings.userData.import.network.source`<br>`The import requires an internet connection for downloading mod source code` | `导入需要联网下载模组源码`<br>→ `导入需要联网下载模组源代码` | 将“源码”统一为“源代码”，下载对象不变。<br>Use the full Chinese term for source code. The download is unchanged. |
| <a id="k546"></a>`app.settings.userData.import.network.precompiled`<br>`The import requires an internet connection for downloading precompiled mod binaries` | `导入需要联网下载预编译的模组文件`<br>→ `导入需要联网下载预编译的模组二进制文件` | 将“预编译的模组文件”明确为二进制文件。<br>Identify the precompiled mod files specifically as binaries. |
| <a id="k547"></a>`app.settings.userData.import.network.sourceAndPrecompiled`<br>`The import requires an internet connection for downloading mod source code and precompiled mod binaries` | `导入需要联网下载模组源码和预编译的模组文件`<br>→ `导入需要联网下载模组源代码和预编译的模组二进制文件` | 将“预编译的模组文件”明确为二进制文件。<br>Identify the precompiled mod files specifically as binaries. |
| <a id="k562"></a>`app.settings.userData.import.abortedSubtitle`<br>`The import was canceled after {{done}} of {{total}} mods. The rest were not imported. Anything already installed was kept.` | `导入在处理完 {{done}} 个模组后取消，共 {{total}} 个。其余模组未导入，已安装的内容予以保留。`<br>→ `导入已取消，已处理 {{done}} 个模组，共 {{total}} 个。其余模组未导入。取消前所做的更改未撤销。` | “已处理”计入跳过和失败的项目。取消前已应用的设置与已完成的模组更改均不会撤销。<br>Processed includes skipped and failed items. Cancellation retains app settings already applied and mod changes already completed. |
| <a id="k564"></a>`app.settings.userData.import.failedSubtitle`<br>`The import could not be completed. See the error for details.` | `无法完成导入，请查看错误详情。`<br>→ `无法完成导入。请查看错误详情。` | 将失败结果和查看错误的操作拆成两句。<br>Separate the failure and the instruction to check the error into two sentences. |

[回目录](#index) · [Index](#index)

<a id="sec-22"></a>

## 22　关于与更新 / About and updates

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k565"></a>`app.about.title`<br>`Windhawk v{{version}}` | `Windhawk版本{{version}}`<br>→ `Windhawk v{{version}}` | 恢复产品名后的版本前缀 v。<br>Restore the version prefix v after the product name. |
| <a id="k566"></a>`app.about.beta`<br>`beta` | `beta版本`<br>→ `Beta 版` | 规范 Beta 标记的大小写与间距。<br>Standardize capitalization and spacing of the Beta label. |
| <a id="k567"></a>`app.about.subtitle`<br>`The customization marketplace for Windows and programs` | `Windows 和程序的自定义插件市场`<br>→ `Windows 和应用程序的个性化市场` | 应用与网站统一称个性化市场，去掉额外的插件限定。<br>Align the app and website description as a customization marketplace without limiting it to plugins. |
| <a id="k568"></a>`app.about.credit`<br>`By <0>{{author}}</0>` | `<0>{{author}}团队倾情巨献</0>`<br>→ `由 <0>{{author}}</0> 开发` | 采用中性开发署名，链接范围仅覆盖作者名。<br>Use a neutral developer credit and link only the author name. |
| <a id="k569"></a>`app.about.update.title`<br>`An update is available` | `更新可用`<br>→ `有可用更新` | 采用自然的中文语序提示有可用更新。<br>Use natural Chinese word order for update availability. |
| <a id="k570"></a>`app.about.update.subtitle`<br>`Consider updating Windhawk to get the latest features and bug fixes` | `更新Windhawk以获得最新功能和错误修复`<br>→ `建议更新 Windhawk，获取包含新功能和问题修复的最新版本` | 用建议语气说明更新的益处。<br>Describe the benefits of updating as a recommendation. |
| <a id="k573"></a>`app.about.update.modal.downloading`<br>`Downloading update...` | `正在下载更新...`<br>→ `正在下载更新…` | 三个句点统一为紧凑的单个省略号。<br>Replace three periods with one compact ellipsis. |
| <a id="k574"></a>`app.about.update.modal.installing`<br>`Installing update...` | `正在安装更新...`<br>→ `正在安装更新…` | 三个句点统一为紧凑的单个省略号。<br>Replace three periods with one compact ellipsis. |
| <a id="k577"></a>`app.about.changelog.title`<br>`What's new in Windhawk` | `Windhawk 新版变化`<br>→ `Windhawk 更新内容` | 用“更新内容”概括本次变化。<br>Use a concise label for what changed in Windhawk. |
| <a id="k583"></a>`app.about.builtWith.vscodium`<br>`A community-driven distribution of Microsoft's VSCode editor` | `由社区维护的 Microsoft VSCode 编辑器`<br>→ `由社区维护的微软 VS Code 编辑器发行版` | 补回发行版含义，规范 VS Code 名称。<br>Restore “distribution” and the spelling of VS Code. |
| <a id="k584"></a>`app.about.builtWith.llvmMingw`<br>`An LLVM/Clang/LLD based mingw-w64 toolchain` | `基于LLVM、Clang和LLD的mingw-w64工具链`<br>→ `基于 LLVM/Clang/LLD 的 mingw-w64 工具链` | 分隔技术名称与中文，保留工具用途。<br>Space technical names and preserve each tool’s purpose. |
| <a id="k585"></a>`app.about.builtWith.minHook`<br>`The minimalistic API hooking library for Windows` | `Windows平台下简单好用的API钩子库`<br>→ `适用于 Windows 的精简 API 钩子库` | 将“简单好用”改为“精简”，对应 minimalistic。<br>Replace “easy to use” with “minimal” to describe the library’s design. |
| <a id="k586"></a>`app.about.builtWith.others`<br>`Other tools and libraries, and a bit of code` | `以及其他工具和库、一些开源代码`<br>→ `以及其他工具、库和一点代码` | 保留原文轻松语气，去掉额外的开源限定。<br>Keep the light tone and remove the added open-source qualifier. |

[回目录](#index) · [Index](#index)

<a id="sec-23"></a>

## 23　安装与开发 / Installation and development

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k587"></a>`app.installModal.title`<br>`Install {{mod}}` | `安装{{mod}}`<br>→ `安装 {{mod}}` | 分隔中文和相邻的产品名或变量。<br>Separate Chinese from the adjacent name or variable. |
| <a id="k588"></a>`app.installModal.warningTitle`<br>`Proceed with care` | `请谨慎安装模组`<br>→ `请谨慎操作` | 两处通用风险提示采用相同措辞。<br>Use the same general caution in both dialogs. |
| <a id="k589"></a>`app.installModal.warningDescription`<br>`Malicious mods can damage your computer or violate your privacy. Install mods only from authors whom you trust.` | `恶意的模组可能会破坏您的电脑系统或侵犯您的个人隐私。确保只从您信任的开发者那里安装模组。`<br>→ `恶意模组可能会损坏电脑或侵犯您的隐私。请只安装您信任的作者编写的模组。` | 简化风险说明，保留对电脑和隐私的影响。<br>Shorten the warning while retaining risks to the computer and privacy. |
| <a id="k590"></a>`app.installModal.externalWarningTitle`<br>`Nobody has reviewed this mod` | ∅<br>→ `此模组尚未经过审核` | 补齐安装前的审核状态提示。<br>Supply the review status before installation. |
| <a id="k591"></a>`app.installModal.externalWarningDescription`<br>`This is an external mod: it was submitted to Windhawk and is waiting for review. You are responsible for installing it.` | ∅<br>→ `这是一个外部模组，已提交至 Windhawk，正在等待审核。安装此模组的风险由您承担。` | 补齐安装前的审核状态提示。<br>Supply the review status before installation. |
| <a id="k592"></a>`app.installModal.externalViewSubmission`<br>`<0>View the submission on GitHub</0>.` | ∅<br>→ `<0>在 GitHub 上查看提交内容</0>。` | 补齐查看 GitHub 提交内容的链接文字。<br>Supply the link label for viewing the submission on GitHub. |
| <a id="k594"></a>`app.installModal.verifiedTooltip`<br>`We verified that this profile belongs to the mod author, but note that <0>verified</0> is not the same as <0>trusted</0>. Make sure you trust the mod author, or carefully inspect the source code before installing.` | `我们已验证此配置文件属于此模组开发者，但请您注意<0>已验证</0>不等于<0>可信</0>。请确保您信任对应的模组开发者，或仔细检查源代码后再进行安装。`<br>→ `我们已核实此账号属于模组作者，但<0>已验证</0>不等于<0>可信</0>。安装前，请确认您信任模组作者，或仔细检查源代码。` | profile 指作者账号，原译误指配置文件。<br>Replace “configuration file” with the author’s account for profile. |
| <a id="k596"></a>`app.installModal.externalAcceptButton`<br>`Install at your own risk` | ∅<br>→ `自行承担风险并安装` | 安装按钮明确由用户承担风险。<br>Make responsibility for risk explicit on the install button. |
| <a id="k598"></a>`app.devTools.install.description`<br>`The development tools are not installed. Install them to create, edit, and fork mods.` | `创建、编辑或派生模组需要安装开发工具。`<br>→ `尚未安装开发工具。安装后即可新建、编辑模组或创建模组副本。` | 补出工具尚未安装的状态，“派生”改为与按钮一致的“创建副本”。<br>State that tools are missing and replace “derive” with the button wording “create a copy”. |
| <a id="k605"></a>`app.devModeAction.message`<br>`Creating and modifying mods requires some knowledge of C/C++ development for Windows. If you're not sure what that means, perhaps these options are not for you.` | `创建和修改模组需要一定的Windows C/C++开发知识。如果您不了解相关知识，建议您不要进行相关操作。`<br>→ `创建和修改模组需要掌握一定的 Windows 平台 C/C++ 开发知识。如果您不熟悉这些内容，可能暂时用不到这些选项。` | 原译劝阻操作，现说明这些选项可能暂时用不到。<br>Replace advice against proceeding with the possibility that these options may not be useful yet. |
| <a id="k608"></a>`app.devModeAction.beginCodingButton`<br>`Begin coding` | `开始编写代码`<br>→ `开始编程` | 按钮用简短动词表达操作。<br>Use a shorter action label. |

[回目录](#index) · [Index](#index)

<a id="sec-24"></a>

## 24　安全模式与编辑器 / Safe mode and editor

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k609"></a>`app.safeMode.alert`<br>`Windhawk is running in safe mode, all code injection functionality is turned off.` | `Windhawk正在安全模式下运行，所有代码注入功能已关闭。`<br>→ `Windhawk 正在安全模式下运行，所有代码注入功能均已关闭。` | 明确安全模式下代码注入已关闭。<br>State that code injection is disabled in safe mode. |
| <a id="k610"></a>`app.safeMode.offButton`<br>`Turn off safe mode` | `退出安全模式`<br>→ `关闭安全模式` | 用“关闭”表示停用模式，区别于退出应用。<br>Use “turn off” to distinguish disabling the mode from exiting the app. |
| <a id="k611"></a>`app.safeMode.offConfirm`<br>`Windhawk will be restarted to apply the settings.` | `Windhawk 将重新启动以应用设置。`<br>→ `Windhawk 将重启以应用设置。` | 用“重启”统一按钮和结果提示。<br>Use the same concise restart verb in controls and notices. |
| <a id="k612"></a>`app.safeMode.offConfirmOk`<br>`Restart Windhawk` | `重启Windhawk`<br>→ `重启 Windhawk` | 分隔中文和相邻的产品名或变量。<br>Separate Chinese from the adjacent name or variable. |
| <a id="k613"></a>`app.modPreview.notCompiled`<br>`Mod needs to be compiled before it can be previewed` | `模组需要编译后才可预览`<br>→ `编译模组后才能预览` | 先说明编译是预览前提。<br>Put the compilation prerequisite before preview. |
| <a id="k616"></a>`app.sidebar.enableLogging`<br>`Enable logging` | `启用日志`<br>→ `启用日志记录` | 明确启用的是日志记录功能。<br>Specify that the action enables logging. |
| <a id="k622"></a>`app.sidebar.showLogOutput`<br>`Show log output` | `显示输出的日志`<br>→ `显示日志输出` | 两处操作同样命名为显示日志输出。<br>Use “show log output” for both controls. |
| <a id="k625"></a>`app.sidebar.exitConfirmation`<br>`Changes since the last successful compilation will be lost` | `确认退出？自上次成功编译以来的更改将丢失`<br>→ `上次成功编译后的更改将丢失` | 删去额外的退出提问，直接说明成功编译后的改动会丢失。<br>Drop the added exit question and state the loss of edits since the last successful compilation. |
| <a id="k627"></a>`app.sidebar.exitButtonCancel`<br>`Stay` | `停留`<br>→ `不退出` | 把“停留”写成对退出操作的明确否定。<br>Replace “stay” with an explicit choice not to exit. |

[回目录](#index) · [Index](#index)

<a id="sec-25"></a>

## 25　网站 / Website

| 键与英文 / Key and source | 原译 → 修订 / Before → after | 理由 / Rationale |
|---|---|---|
| <a id="k632"></a>`app.website.appHeader.contributeTranslation`<br>`Contribute a new translation` | `贡献新的翻译`<br>→ `参与翻译` | 与应用设置共用“参与翻译”，沿用网站的短链接格式。<br>Match the invitation in app settings and keep the website’s short link format. |
| <a id="k633"></a>`app.website.home.tagline`<br>`The customization marketplace for Windows and programs` | `Windows 和程序的自定义插件市场`<br>→ `Windows 和应用程序的个性化市场` | 应用与网站统一称个性化市场，去掉额外的插件限定。<br>Align the app and website description as a customization marketplace without limiting it to plugins. |
| <a id="k634"></a>`app.website.home.getInvolved`<br>`Get involved` | `参与项目`<br>→ `参与社区` | 用社区称呼与 Discord 入口对应。<br>Match the community wording to the Discord destination. |
| <a id="k635"></a>`app.website.home.joinDiscord`<br>`Join the Windhawk community on Discord` | `加入 Windhawk 的 Discord 群组`<br>→ `加入 Discord 上的 Windhawk 社区` | 用社区称呼与 Discord 入口对应。<br>Match the community wording to the Discord destination. |
| <a id="k636"></a>`app.website.home.discussWindhawk`<br>`Discuss Windhawk on GitHub Discussions` | `在 Github 仓库的 Discussions 分区上讨论 Windhawk`<br>→ `在 GitHub Discussions 上讨论 Windhawk` | 采用 GitHub Discussions 的产品拼写。<br>Use the product name GitHub Discussions. |
| <a id="k637"></a>`app.website.home.discussMods`<br>`Discuss Windhawk mods on GitHub Discussions` | `在 Github 仓库的 Discussions 分区上讨论 Windhawk 模组`<br>→ `在 GitHub Discussions 上讨论 Windhawk 模组` | 采用 GitHub Discussions 的产品拼写。<br>Use the product name GitHub Discussions. |
| <a id="k638"></a>`app.website.home.browseLinks`<br>`Browse for other useful links` | `浏览其他有用链接`<br>→ `浏览其他实用链接` | 用简短的“实用链接”作入口。<br>Use a compact label for useful links. |
| <a id="k640"></a>`app.website.home.robust`<br>`Robust` | `稳健`<br>→ `稳定可靠` | 将“稳健”换成描述软件表现的“稳定可靠”。<br>Express robustness as stability and reliability. |
| <a id="k641"></a>`app.website.home.robustDescription`<br>`Stability and performance are a very high priority for Windhawk. It was designed to be constantly running in the background without having a noticeable impact on the system.` | `稳定性和性能是 Windhawk 的重中之重。它的设计初衷是在后台持续运行，同时不对系统产生任何明显的性能影响。`<br>→ `Windhawk 将稳定性和性能放在首位。它可以一直在后台运行，对系统的影响微乎其微。` | 直接说明后台运行对系统的影响。<br>Describe the impact of background operation directly. |
| <a id="k642"></a>`app.website.home.simple`<br>`Simple` | `简易`<br>→ `简单易用` | “简易”改为“简单易用”，突出使用体验。<br>Change “simple” to “easy to use” to focus on usability. |
| <a id="k643"></a>`app.website.home.simpleDescription`<br>`There's no need to be a computer expert to use Windhawk, it can be used by everybody. Sophisticated mods can be installed with just a couple of clicks, and customized via user friendly options.` | `使用 Windhawk 无需具备专业的电脑知识，它适合所有人。只需点击几下即可安装功能强大的模组，并通过简洁明了的选项进行自定义。`<br>→ `使用 Windhawk 无需精通电脑。功能强大的模组也只需点击几下就能安装，还能通过直观的设置按需调整。` | 用“功能强大”传达对模组的正面描述，保留易于安装和调整的重点。<br>Describe the mods positively as powerful and retain the emphasis on easy installation and customization. |
| <a id="k644"></a>`app.website.home.transparent`<br>`Transparent` | `透明`<br>→ `公开透明` | 将“透明”具体化为“公开透明”，呼应可审阅源代码。<br>Expand “transparent” to “open and transparent” to reflect source availability. |
| <a id="k645"></a>`app.website.home.transparentDescription`<br>`The mods that Windhawk offers are not black boxes. Each mod comes in the form of source code, which can be reviewed to make sure that the mod does exactly what it says.` | `Windhawk 提供的模组绝非“黑箱”。每个模组都提供源代码，用户可以查阅代码，确保模组的功能与其描述完全一致。`<br>→ `Windhawk 提供的模组都以源代码形式发布。您可以查看代码，核对模组的实际行为是否与说明一致。` | 用查看源代码核对行为解释透明度。<br>Explain transparency through checking behavior against source code. |
| <a id="k648"></a>`app.website.modDetails.notInstalled`<br>`Windhawk doesn't seem to be installed. <0>Get Windhawk</0> to install this mod.` | `似乎还没有安装 Windhawk。请先<0>获取 Windhawk</0>，再安装此模组。`<br>→ `您似乎尚未安装 Windhawk。请先<0>获取 Windhawk</0>，再安装此模组。` | 统一使用“您”，明确提示面向当前用户。<br>Use consistent polite address for the current user. |
| <a id="k663"></a>`app.website.download.newVersionAvailable`<br>`A new Windhawk version is available` | `有新的 Windhawk 版本可用`<br>→ `Windhawk 有新版本` | 点明有新版的是 Windhawk，区别于模组更新。<br>Name Windhawk as the product with a new version to distinguish mod updates. |

[回目录](#index) · [Index](#index)

[返回 PR 正文](https://github.com/ramensoftware/windhawk-translate/pull/129) · [术语](../GLOSSARY.md) · [规范](../STYLE-GUIDE.md) · [理由](REVISION-REPORT.md) · [明细](CHANGELOG.md) · [核验](QA.md)

[Back to PR](https://github.com/ramensoftware/windhawk-translate/pull/129) · [Glossary](../GLOSSARY.md) · [Style](../STYLE-GUIDE.md) · [Rationale](REVISION-REPORT.md) · [Changes](CHANGELOG.md) · [QA](QA.md)
