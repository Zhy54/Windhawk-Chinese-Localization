# Windhawk 简中术语表 / Simplified Chinese glossary

[返回 PR 正文](https://github.com/ramensoftware/windhawk-translate/pull/129) · [术语](GLOSSARY.md) · [规范](STYLE-GUIDE.md) · [理由](PR_129/REVISION-REPORT.md) · [明细](PR_129/CHANGELOG.md) · [核验](PR_129/QA.md)

[Back to PR](https://github.com/ramensoftware/windhawk-translate/pull/129) · [Glossary](GLOSSARY.md) · [Style](STYLE-GUIDE.md) · [Rationale](PR_129/REVISION-REPORT.md) · [Changes](PR_129/CHANGELOG.md) · [QA](PR_129/QA.md)

适用于 2.0 Beta 1。实例列出英文基线和当前简中译文。参看[创建副本](PR_129/REVISION-REPORT.md#r120)和[账号验证](PR_129/REVISION-REPORT.md#r594)的选词依据。

For 2.0 Beta 1. Examples show the English baseline and the current Chinese wording. See the reasoning for [creating a copy](PR_129/REVISION-REPORT.md#r120) and [account verification](PR_129/REVISION-REPORT.md#r594).

- [模组、来源与版本](#s1) / [Mods, origin and versions](#s1)
- [配置、备份与进程](#s2) / [Configuration, backups and processes](#s2)
- [Windows 与工具](#s3) / [Windows and tools](#s3)
- [评价与更新](#s4) / [Feedback and updates](#s4)
- [同词在不同界面中的译法](#s5) / [Terms with different meanings across screens](#s5)

<a id="s1"></a>

## 模组、来源与版本 / Mods, origin and versions

| English | 简中 | 实例 / Example | 用法与理由 / Use and rationale |
|---|---|---|---|
| mod | 模组 | `Mods`<br>`模组` | 应用和网站共用一个名称，方便跨页查找。<br>One label makes mods easy to find across the app and website. |
| mod author | 模组作者 | `Mod author`<br>`模组作者` | 标明作品归属，与开发工具的名称区分。<br>Identifies authorship and distinguishes the role from development tools. |
| catalog | 模组库 | `Catalog`<br>`模组库` | 收录模组的来源，“目录”容易让人想到文件夹。<br>Names the collection of mods. “Directory” could suggest a folder. |
| external mod | 外部模组 | `Show external mods (experimental)`<br>`显示外部模组（实验性）` | 在此版本中指已提交、等待审核的模组。<br>In this release these mods have been submitted and await review. |
| external version | 外部版本 | `Replace the external version`<br>`替换外部版本` | 替换操作的对象，按来源区分。<br>Identifies the version being replaced by origin. |
| catalog version | 模组库版本 | `Switch to the catalog version`<br>`切换到模组库版本` | 切换操作的目标，按来源区分。<br>Identifies the destination of a switch by origin. |
| edited locally | 已在本地修改 | `Mod was edited locally`<br>`模组已在本地修改` | 表示此模组经过本地编辑。<br>Indicates that this mod has local edits. |
| pre-release | 预发布版 | `pre-release`<br>`预发布版` | 描述发布阶段，比“预览版”覆盖面更广。<br>Describes a release stage broader than a preview. |
| Fork | 创建副本 | `Fork`<br>`创建副本` | 新模组有独立 ID。“分支”暗示同一仓库中的开发线，“克隆”容易让人想到复制仓库。<br>The new mod has its own ID. “Branch” suggests a development line and “clone” may suggest duplicating a repository. |
| remove | 移除 | `Remove mod`<br>`移除模组` | 对象是模组，也可用于移除列表项。<br>Used for removing a mod or list item. |
| unload | 从进程中卸载 | `Windhawk will exit and all mods will be unloaded. Windhawk will be started automatically on the next system startup, unless the option below is checked.`<br>`Windhawk 将退出，所有模组都将从进程中卸载。除非勾选下方选项，否则 Windhawk 会在下次系统启动时自动运行。` | 说明退出应用时模组从哪里卸载。<br>Names the process from which the mod is unloaded on exit. |
| uninstall | 卸载 | `&Uninstall`<br>`卸载(&U)` | 安装程序中的软件移除操作。<br>Removes installed software in the installer. |

<a id="s2"></a>

## 配置、备份与进程 / Configuration, backups and processes

| English | 简中 | 实例 / Example | 用法与理由 / Use and rationale |
|---|---|---|---|
| app settings | 应用设置 | `App settings`<br>`应用设置` | 指 Windhawk 自身的选项。<br>Options for Windhawk itself. |
| mod settings | 模组设置 | `Mod settings`<br>`模组设置` | 指模组提供的可调选项。<br>Adjustable options exposed by the mod. |
| configuration | 配置 | `Choose what to include. For each mod, Settings are its adjustable options, and Configuration is its enabled state and advanced options, like custom process inclusion/exclusion lists and debug logging.`<br>`选择要导出的内容。每个模组的“设置”指可调整的选项，“配置”包括启用状态和高级选项，如自定义进程包含列表、排除列表和调试日志。` | 导出时含启用状态及高级选项，和设置分列。<br>Includes enabled state and advanced options, exported separately from settings. |
| backup / archive | 备份、备份文件 | `From a backup file`<br>`从备份文件导入` | 指磁盘文件时补出“文件”。<br>Specify a file when referring to an archive on disk. |
| export | 导出 | `Export...`<br>`导出…` | 将所选内容保存到文件。<br>Save selected data to a file. |
| import | 导入 | `Import...`<br>`导入…` | 将备份内容读入 Windhawk。<br>Read backup data into Windhawk. |
| restore | 还原 | `Already installed - importing it replaces its current settings and configuration: checked parts take the archive's values, and unchecked parts reset to the mod's defaults.`<br>`此模组已安装。导入会覆盖当前的设置和配置。勾选的部分从备份中还原，未勾选的部分重置为模组默认值。` | 勾选部分使用备份值。<br>Checked items take their values from the backup. |
| reset to default | 恢复默认值 | `Reset to default: {{value}}`<br>`恢复默认值：{{value}}` | 恢复操作用“恢复默认值”，导入后果用“重置为模组默认值”。<br>Use “restore default” for the action and “reset to mod defaults” for an import consequence. |
| process inclusion list | 进程包含列表 | `Process inclusion list`<br>`进程包含列表` | 全局规则，结合排除列表的状态理解。<br>A global rule interpreted alongside the exclusion list. |
| process exclusion list | 进程排除列表 | `Process exclusion list`<br>`进程排除列表` | 与包含列表成对命名，便于比较。<br>The paired name makes the two global lists easy to compare. |
| custom process inclusion list | 自定义进程包含列表 | `Custom process inclusion list`<br>`自定义进程包含列表` | “自定义”标出单个模组的附加规则。<br>“Custom” identifies an extra rule for one mod. |
| custom process exclusion list | 自定义进程排除列表 | `Custom process exclusion list`<br>`自定义进程排除列表` | 附加排除项只针对当前模组。<br>Additional exclusions apply to the current mod. |
| critical system process | 关键系统进程 | `Exclude critical system processes`<br>`排除关键系统进程` | 用于说明有特殊匹配规则的进程。<br>Identifies processes with special matching rules. |
| wildcard / pattern | 通配符 | `Consider inclusion list patterns for critical system processes`<br>`允许用包含列表中的通配符匹配关键系统进程` | 此处为匹配模式，示例中的星号原样保留。<br>Refers to matching patterns. Keep literal asterisks in examples. |
| precompiled mod binaries | 预编译的模组二进制文件 | `The import requires an internet connection for downloading precompiled mod binaries`<br>`导入需要联网下载预编译的模组二进制文件` | 区别下载编译产物与下载源代码。<br>Distinguishes downloading compiled files from downloading source. |
| compile locally | 在本地编译 | `Compile mods locally`<br>`在本地编译模组` | 与下载预编译文件对应。<br>The alternative to downloading a precompiled file. |
| debug logging | 调试日志 | `Debug logging is enabled`<br>`已启用调试日志` | 在开关和状态提示中沿用同一名称。<br>Use the same name in switches and status text. |
| log output | 日志输出 | `Show log output`<br>`显示日志输出` | 显示已有输出，区别于启用记录。<br>Displays output as distinct from enabling logging. |

<a id="s3"></a>

## Windows 与工具 / Windows and tools

| English | 简中 | 实例 / Example | 用法与理由 / Use and rationale |
|---|---|---|---|
| toolkit | 工具箱 | `Windhawk toolkit`<br>`Windhawk 工具箱` | 托盘、标题和设置共用一个名称。<br>One name across the tray, title and settings. |
| development tools | 开发工具 | `Install development tools`<br>`安装开发工具` | 创建、编辑和编译模组所用的工具。<br>Used to create, edit and compile mods. |
| developer mode | 开发者模式 | `Developer mode`<br>`开发者模式` | 决定开发操作是否可见。<br>Controls visibility of developer actions. |
| safe mode | 安全模式 | `Windows is running in safe mode. Would you like to enable safe mode in Windhawk? All code injection functionality will be turned off.`<br>`Windows 正在安全模式下运行。是否也为 Windhawk 启用安全模式？这会关闭所有代码注入功能。` | 必要时写出 Windows 和 Windhawk 的区别。<br>Name Windows and Windhawk where their safe modes could be confused. |
| access key | 访问键 | `&Reinstall`<br>`重新安装(&R)` | 菜单或对话框中的字母由 & 标明。<br>An ampersand marks a letter in a menu or dialog. |
| administrator rights | 管理员权限 | `Windhawk requires administrator rights, but for a single-user computer, getting the UAC prompt every time can be annoying, so Windhawk bypasses it. Enable this option to require UAC elevation for running Windhawk.`<br>`Windhawk 需要管理员权限才能运行。在单用户电脑上，每次启动时都弹出用户帐户控制（UAC）提示可能会造成打扰，因此 Windhawk 默认跳过该提示。开启此选项后，启动 Windhawk 时需通过 UAC 提升权限。` | 指运行所需权限。<br>The privileges needed to run the app. |
| User Account Control | 用户帐户控制（UAC） | `Require UAC elevation for running Windhawk`<br>`启动 Windhawk 时要求通过 UAC 提升权限` | 标题用缩写，说明中首次写全称。<br>Use the abbreviation in the label and expand it in the description. |
| single-user computer | 单用户电脑 | `Windhawk requires administrator rights, but for a single-user computer, getting the UAC prompt every time can be annoying, so Windhawk bypasses it. Enable this option to require UAC elevation for running Windhawk.`<br>`Windhawk 需要管理员权限才能运行。在单用户电脑上，每次启动时都弹出用户帐户控制（UAC）提示可能会造成打扰，因此 Windhawk 默认跳过该提示。开启此选项后，启动 Windhawk 时需通过 UAC 提升权限。` | 指使用环境，保留原文对人数和帐户数的概括。<br>Describes the environment without specifying user or account counts. |
| initialization | 初始化 | `Mod initialization dialog delay`<br>`模组初始化窗口显示延迟` | 注意区分初始化和进度窗口出现的时间。<br>Distinguish initialization from when its progress window appears. |
| profile | 账号 | `We verified that this profile belongs to the mod author, but note that <0>verified</0> is not the same as <0>trusted</0>. Make sure you trust the mod author, or carefully inspect the source code before installing.`<br>`我们已核实此账号属于模组作者，但<0>已验证</0>不等于<0>可信</0>。安装前，请确认您信任模组作者，或仔细检查源代码。` | 验证的是模组作者的身份归属。<br>Verification concerns ownership of the author’s account. |
| verified / trusted | 已验证 / 可信 | `We verified that this profile belongs to the mod author, but note that <0>verified</0> is not the same as <0>trusted</0>. Make sure you trust the mod author, or carefully inspect the source code before installing.`<br>`我们已核实此账号属于模组作者，但<0>已验证</0>不等于<0>可信</0>。安装前，请确认您信任模组作者，或仔细检查源代码。` | 前者确认身份，后者由用户判断。<br>The former confirms identity. The latter is the user’s judgment. |

<a id="s4"></a>

## 评价与更新 / Feedback and updates

| English | 简中 | 实例 / Example | 用法与理由 / Use and rationale |
|---|---|---|---|
| reply | 回复 | `Reply`<br>`回复` | 用于回应一条评价。<br>A response to a review. |
| Top | 获票最多 | `Top`<br>`获票最多` | 评价按票数排序。<br>Orders reviews by votes. |
| Top rated | 评分最高 | `Top rated`<br>`评分最高` | 模组按评分排序。<br>Orders mods by rating. |
| Skip version | 跳过版本 | `Skip version {{version}}`<br>`跳过版本 {{version}}` | 仅针对指定版本。<br>Applies only to the specified version. |
| Never offer updates | 不再主动提供更新 | `Never offer updates`<br>`不再主动提供更新` | 持续控制当前模组的常规更新入口。<br>A persistent choice about normal update offers for one mod. |
| Allow updates | 允许更新 | `Allow updates`<br>`允许更新` | 恢复当前模组的更新选项。<br>Restores the update option for this mod. |
| changelog | 更新日志 | `Changelog`<br>`更新日志` | 历次变更记录。产品新版介绍用“Windhawk 更新内容”。<br>A history of changes. The product announcement uses “What’s new in Windhawk”. |

<a id="s5"></a>

## 同词在不同界面中的译法 / Terms with different meanings across screens

| English | 简中 | 实例 / Example | 用法与理由 / Use and rationale |
|---|---|---|---|
| empty · form | 留空 | `Enter an absolute path, or leave it empty`<br>`请输入绝对路径，或留空` | 普通输入框可直接清空。<br>Clear the regular input field directly. |
| empty string · YAML | 空字符串 | `empty or an absolute path`<br>`空字符串或绝对路径` | `path:` 会得到 `null`。用 `path: ""` 清空路径，颜色设置同理。<br>`path:` produces `null`. Use `path: ""` to clear the path. The same rule applies to colors. |
| Name · reviews | 署名 | `Name`<br>`署名` | 评价上公开显示的名字。必填和过长提示同用“署名”。<br>A public byline. Required-field and length messages repeat the same term. |
| Name · groups | 名称 | `Group name`<br>`分组名称` | 指对象名称，可据此判断重名。<br>A group identifier used to detect duplicates. |
| Review · feedback | 评价 | `Write a review`<br>`写评价` | 用户发表使用感受。<br>A user shares their experience. |
| Review · moderation | 审核 | `Thanks - your review will appear once it has been reviewed`<br>`感谢您的评价！评价将在审核通过后显示` | 评价发布前的审核。<br>Moderation before feedback is published. |
| Review · code | 审核 | `Nobody has reviewed this mod`<br>`此模组尚未经过审核` | 此处审核对象是模组。<br>Here the mod itself is under review. |
| Source · filter | 来源 | `Source`<br>`来源` | 用于区分模组库和外部模组。<br>Distinguishes catalog and external mods. |
| Source · backup | 源代码 | `Embed source for offline restore`<br>`嵌入源代码以便离线还原` | 指备份中可嵌入的代码。<br>Code that can be embedded in the backup. |
| Shortcut · desktop | 快捷方式 | `Desktop Shortcut`<br>`桌面快捷方式` | 指向程序的文件。<br>A file pointing to the application. |
| Shortcut · keyboard | 快捷键 | `Edit shortcut`<br>`编辑快捷键` | 可由用户设置的按键组合。<br>A configurable key combination. |
| Issue · GitHub | Issue | `Share your experience with the mod to help others decide whether to install it. Found a bug or have an idea for a feature? Please <0>open an issue on GitHub</0> instead.`<br>`分享您使用此模组的体验，帮助他人决定是否安装。发现问题或有功能建议？请改为<0>在 GitHub 上提交 Issue</0>。` | 保留平台用语，方便找到 Issues 入口。<br>Retain the platform term to help users find the Issues tab. |
| Issue · troubleshooting | 问题 | `Can be useful for troubleshooting issues with the mod.`<br>`可用于排查模组问题。` | 指模组运行中遇到的问题。<br>A problem encountered while running a mod. |

[返回 PR 正文](https://github.com/ramensoftware/windhawk-translate/pull/129) · [术语](GLOSSARY.md) · [规范](STYLE-GUIDE.md) · [理由](PR_129/REVISION-REPORT.md) · [明细](PR_129/CHANGELOG.md) · [核验](PR_129/QA.md)

[Back to PR](https://github.com/ramensoftware/windhawk-translate/pull/129) · [Glossary](GLOSSARY.md) · [Style](STYLE-GUIDE.md) · [Rationale](PR_129/REVISION-REPORT.md) · [Changes](PR_129/CHANGELOG.md) · [QA](PR_129/QA.md)
