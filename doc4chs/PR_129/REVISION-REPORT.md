<a id="index"></a>

# 修订理由 / Reasons for revision

[返回 PR 正文](https://github.com/ramensoftware/windhawk-translate/pull/129) · [术语](../GLOSSARY.md) · [规范](../STYLE-GUIDE.md) · [理由](REVISION-REPORT.md) · [明细](CHANGELOG.md) · [核验](QA.md)

[Back to PR](https://github.com/ramensoftware/windhawk-translate/pull/129) · [Glossary](../GLOSSARY.md) · [Style](../STYLE-GUIDE.md) · [Rationale](REVISION-REPORT.md) · [Changes](CHANGELOG.md) · [QA](QA.md)

按修改原因选例。每例列出完整的英文原文和两版简中译文，英文释义分别说明两版译文的含义。∅ 表示缺译。

Examples are grouped by reason. Each example includes the full English source and both Chinese translations, with English glosses explaining each translation. ∅ marks missing text.

- [PR #129 审阅后续](#pr129-follow-up) / [PR #129 review follow-up](#pr129-follow-up)
- [PR #129 收尾](#pr129-final-follow-up) / [PR #129 final follow-up](#pr129-final-follow-up)
- [纠正页面用途](#r11) / [Correcting the screen’s purpose](#r11)
- [纠正建议的对象与强度](#r15) / [Restoring the intended advice](#r15)
- [纠正否定范围](#r422) / [Correcting the scope of negation](#r422)
- [纠正列表方向](#r319) / [Correcting the destination list](#r319)
- [按对象消除一词多义](#r594) / [Resolving a word with multiple senses](#r594)
- [恢复访问键字母](#r16) / [Restoring an access letter](#r16)
- [区分更新与升级安装](#r17) / [Distinguishing update from upgrade installation](#r17)
- [跟进英文访问键变更](#r70) / [Following a changed mnemonic](#r70)
- [跟进英文指代变化](#r336) / [Following a change in subject](#r336)
- [补回原文新增的行为](#r453) / [Restoring behavior added to the source](#r453)
- [按操作结果选词](#r120) / [Naming the result of an action](#r120)
- [明确持续设置的作用范围](#r204) / [Defining a persistent option](#r204)
- [按触发条件描述状态](#r234) / [Describing the trigger](#r234)
- [避免添加额外条件](#r475) / [Avoiding an extra condition](#r475)
- [明确等待的对象](#r480) / [Identifying what is delayed](#r480)
- [提高符号键的辨识度](#r406) / [Making a punctuation key legible](#r406)
- [适度扩大邀请范围](#r444) / [Broadening an invitation](#r444)
- [调整信息顺序](#r195) / [Changing information order](#r195)
- [并列呈现操作后果](#r520) / [Presenting consequences in parallel](#r520)
- [补齐缺失的风险提示](#r467) / [Supplying a missing warning](#r467)
- [说明随回复提交的信息](#r166) / [Identifying what a reply includes](#r166)
- [明确取消操作的影响](#r562) / [Clarifying the effect of cancellation](#r562)

<a id="pr129-follow-up"></a>

## PR #129 审阅后续 / PR #129 review follow-up

首轮审阅后，从已提交稿 `c86da49` 到 `4eac7e2` 共更新 11 条。以下是维护者 m417z 明确的程序行为，以及根据 Claude 审阅所做的调整。 [维护者答复与 Claude 审阅](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7839296127)

The first follow-up, from `c86da49` to `4eac7e2`, revised 11 strings. It records the behavior clarified by maintainer m417z and the changes made following the Claude review. [Maintainer reply and Claude review](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7839296127)

| 条目 / Strings | 中文 | English |
|---|---|---|
| [颜色](CHANGELOG.md#k269)与[路径](CHANGELOG.md#k270) / [Color](CHANGELOG.md#k269) and [path](CHANGELOG.md#k270) | 维护者将两条英文提示明确为“空字符串”，并说明冒号后留空会先得到 null。简中跟进为“空字符串”，报错已另行用引号显示收到的值。普通输入框仍写“留空”。 | The maintainer clarified both English hints to say “empty string” and noted that a blank value after the colon produces null first. Chinese now says “empty string”. The surrounding error quotes the received value. The regular fields still tell users to leave them blank. |
| [取消导入](#r562) / [Canceling import](#r562) | 已应用的设置、已完成的安装和覆盖均包含在“取消前所做的更改”中。 | “Changes made before cancellation” covers app settings already applied and mod installs and overwrites already completed. |
| [替换模组库版本](CHANGELOG.md#k349)和[替换外部版本](CHANGELOG.md#k351) / [Replacing the catalog version](CHANGELOG.md#k349) and [replacing the external version](CHANGELOG.md#k351) | 安装对话框中的 this version 指当前页面展示的版本。两条提示分别写清替换方向，都用“保留模组原有设置”。 | In the install dialog, “this version” is the one on the current page. The two prompts spell out opposite replacement directions and both say that existing mod settings are kept. |
| [收起控件](CHANGELOG.md#k286)与[列表提示](CHANGELOG.md#k342) / [Collapse control](CHANGELOG.md#k286) and [list notice](CHANGELOG.md#k342) | 与其他控件统一用“收起”，并在模组不再列出的提示中点明是外部模组列表。 | Match the other collapse controls and name the external mods list in the delisting notice. |
| [设置](CHANGELOG.md#k444)与[网站](CHANGELOG.md#k632) / [Settings](CHANGELOG.md#k444) and [website](CHANGELOG.md#k632) | 两处共用“参与翻译”，同时涵盖新增语言和修订现有译文。 | Both links invite users to contribute to translations, covering new languages and revisions. |
| [官网介绍](CHANGELOG.md#k643)与[系统不稳定提示](CHANGELOG.md#k67) / [Website introduction](CHANGELOG.md#k643) and [instability notice](CHANGELOG.md#k67) | 介绍用“功能强大”描述模组。系统提示保留两处可能性，分别是故障原因和处理效果。 | The introduction describes mods as powerful. The system notice retains both qualifications, about the cause and about whether the suggested actions may help. |

同时沿用此前的[未加载](https://github.com/ramensoftware/windhawk-translate/pull/129#discussion_r4954042640)和[随回复提交版本号](#r166)两处处理。维护者认可回复版本的简中写法，并保留英文。 [维护者答复](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7839296127)

The earlier [mod status](https://github.com/ramensoftware/windhawk-translate/pull/129#discussion_r4954042640) and [reply version](#r166) revisions still apply. The maintainer accepted the explicit Chinese reply wording and kept the English. [Maintainer reply](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7839296127)

[回目录](#index) · [Index](#index)

<a id="pr129-final-follow-up"></a>

## PR #129 收尾 / PR #129 final follow-up

按维护者回复，收尾提交修订四条已有译文，并新增两条译者署名链接。核验记录保留了最初提出的两处英文范围问题及结论。 [维护者回复](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7845877300) · [收尾提交](https://github.com/Zhy54/Windhawk-Chinese-Localization/commit/003950911ca35fbeddbf620fb0736daadd607a88) · [英文范围核验](QA.md#source)

In response to the maintainer, the final commit revises four existing strings and adds two translator credit links. The QA record retains both original questions about the English wording and their resolutions. [Maintainer reply](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7845877300) · [Final commit](https://github.com/Zhy54/Windhawk-Chinese-Localization/commit/003950911ca35fbeddbf620fb0736daadd607a88) · [Source scope](QA.md#source)

| 条目 / Item | 中文 | English |
|---|---|---|
| [导入警告](CHANGELOG.md#k538) / [Import warning](CHANGELOG.md#k538) | 把“文件中的所有模组”收窄为“所选模组”，与实际导入和新版英文的范围一致。 | Specify “the selected mods” to match what the import does and what the updated English says. |
| [隐藏托盘图标](CHANGELOG.md#k471) / [Hidden tray icon](CHANGELOG.md#k471) | 补上“从托盘”，明确关闭此选项是从托盘退出的前提。 | Add “from the tray” to identify the exit path that requires disabling this setting first. |
| [关于页署名](CHANGELOG.md#k568) / [About page credit](CHANGELOG.md#k568) | 改为“由……开发”，链接只覆盖开发者名称。 | Use a neutral developer credit and link only the developer name. |
| [译者署名](CHANGELOG.md#k445) / [Translator credits](CHANGELOG.md#k445) | 原译者居首并保留原联系方式，新增本次译者署名及联系方式，并以 GitHub 用户名和主页致谢 keflag 在 #116 中的贡献。 | Keep the original translators first with their contact link, add the current translator and contact link, and acknowledge keflag’s work on #116 using the GitHub handle and profile. |

[回目录](#index) · [Index](#index)

<a id="r11"></a>

## 纠正页面用途 / Correcting the screen’s purpose

`setup.INSTALLED_HEADER`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Already Installed` |
| 原简中 / Before | `安装方式` |
| 原意英释 / Old meaning | Installation method |
| 修订 / After | `检测到已安装的版本` |
| 新意英释 / New meaning | An installed version was detected |

此页告知已有安装。选择安装类型另有页面。 [逐键对照](CHANGELOG.md#k11)

This screen reports an existing installation. Installation type is chosen elsewhere. [Change entry](CHANGELOG.md#k11)

<a id="r15"></a>

## 纠正建议的对象与强度 / Restoring the intended advice

`setup.INSTALLED_NEW`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `A newer version of $(^NameDA) is already installed! It is not recommended that you install an older version. If you really want to install this older version, it's better to uninstall the current version first. Select the operation you want to perform.` |
| 原简中 / Before | `新版本的$(^NameDA)已安装在此电脑中！强烈建议您安装新版本，如果您想要安装旧版本，请先卸载当前版本后再安装旧版本。选择您想要执行的操作：` |
| 原意英释 / Old meaning | The new version of $(^NameDA) is installed on this computer! We strongly recommend installing the new version. If you want the old version, uninstall the current version first and then install the old one. Choose an action. |
| 修订 / After | `此电脑上已安装较新版本的 $(^NameDA)！不建议降级。如果确实要安装旧版，建议先卸载当前版本。请选择要执行的操作。` |
| 新意英释 / New meaning | A newer version of $(^NameDA) is installed on this computer! Downgrading is not recommended. If you really want the older version, we recommend uninstalling the current one first. Choose an action. |

电脑上已是较新版本。旧译建议重复安装新版，并将先卸载写成必要步骤。 [逐键对照](CHANGELOG.md#k15)

The newer version is already present. The old text recommended installing it again and made prior removal sound mandatory. [Change entry](CHANGELOG.md#k15)

<a id="r422"></a>

## 纠正否定范围 / Correcting the scope of negation

`app.home.featuredMods.noMods`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `There are no featured mods that haven't been installed yet` |
| 原简中 / Before | `尚未安装任何精选模组` |
| 原意英释 / Old meaning | No featured mods have been installed. |
| 修订 / After | `没有尚未安装的精选模组` |
| 新意英释 / New meaning | No featured mods remain uninstalled. |

原译把没有剩余项目说成一项也没装，可能让用户误判安装状态。 [逐键对照](CHANGELOG.md#k422)

The previous message said none were installed when none were left to install. This could mislead users about what they had installed. [Change entry](CHANGELOG.md#k422)

<a id="r319"></a>

## 纠正列表方向 / Correcting the destination list

`app.modDetails.advanced.customList.descriptionExclusion`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `A custom list of additional executable file names/paths that the mod will exclude from targeting. The list is added to the exclusion list that the mod author defined to determine which processes to target. For each process, the mod is loaded if the executable file path matches one of the include entries and doesn't match any exclude entry.` |
| 原简中 / Before | `模组将作用于不在此自定义列表中的可执行文件/路径。该列表被添加到模组开发者定义的包含列表中，以确定目标进程。对于每个进程，如果可执行文件/路径匹配一个包含项，而不匹配任何排除项，则加载模组。` |
| 原意英释 / Old meaning | The mod targets executable files or paths outside this custom list. The list is added to the developer’s inclusion list to determine target processes. For each process, the mod loads if the executable file or path matches an inclusion and no exclusions. |
| 修订 / After | `在此指定模组还要排除哪些程序，可填写可执行文件名或路径。列表中的条目会追加到模组作者定义的排除列表中。只有当进程的可执行文件路径匹配至少一个包含项，且不匹配任何排除项时，模组才会加载到该进程中。` |
| 新意英释 / New meaning | Enter the names or paths of additional programs to exclude. These entries are appended to the mod author’s exclusion list. The mod loads into a process only if its executable path matches at least one inclusion and no exclusions. |

原译将排除规则写成追加至包含列表，容易使人以为填写这些程序会让模组作用于它们。这里填写的是还要排除的程序。 [逐键对照](CHANGELOG.md#k319)

The previous text put exclusions in the inclusion list, suggesting that the mod would target the listed programs. This field specifies additional programs to exclude. [Change entry](CHANGELOG.md#k319)

<a id="r594"></a>

## 按对象消除一词多义 / Resolving a word with multiple senses

`app.installModal.verifiedTooltip`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `We verified that this profile belongs to the mod author, but note that <0>verified</0> is not the same as <0>trusted</0>. Make sure you trust the mod author, or carefully inspect the source code before installing.` |
| 原简中 / Before | `我们已验证此配置文件属于此模组开发者，但请您注意<0>已验证</0>不等于<0>可信</0>。请确保您信任对应的模组开发者，或仔细检查源代码后再进行安装。` |
| 原意英释 / Old meaning | We verified that this configuration file belongs to the mod developer, but please note that verified does not mean trusted. Make sure you trust the developer or carefully inspect the source code before installing. |
| 修订 / After | `我们已核实此账号属于模组作者，但<0>已验证</0>不等于<0>可信</0>。安装前，请确认您信任模组作者，或仔细检查源代码。` |
| 新意英释 / New meaning | We confirmed that this account belongs to the mod author, but verified does not mean trusted. Before installing, make sure you trust the author or carefully inspect the source code. |

profile 指作者账号。账号身份已验证与是否信任代码是两个判断，保留两个可点击的词。 [逐键对照](CHANGELOG.md#k594)

Profile refers to an account. Identity verification and trust in the code are separate judgments, so both linked terms are preserved. [Change entry](CHANGELOG.md#k594)

<a id="r16"></a>

## 恢复访问键字母 / Restoring an access letter

`setup.REINSTALL`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `&Reinstall` |
| 原简中 / Before | `&重新安装` |
| 原意英释 / Old meaning | Reinstall, with the marker before a Chinese character. |
| 修订 / After | `重新安装(&R)` |
| 新意英释 / New meaning | Reinstall with R as the access key. |

上游允许省略访问键。本稿保留原字母并后置。安装类型中的 S 和 P 同样处理。 [逐键对照](CHANGELOG.md#k16) · [README](https://github.com/ramensoftware/windhawk-translate/blob/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9/README.md)

Upstream permits omission. This revision keeps the original letter at the end, including S and P for the two installation types. [Change entry](CHANGELOG.md#k16) · [README](https://github.com/ramensoftware/windhawk-translate/blob/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9/README.md)

<a id="r17"></a>

## 区分更新与升级安装 / Distinguishing update from upgrade installation

`setup.UPDATE`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Up&date` |
| 原简中 / Before | `升级安装` |
| 原意英释 / Old meaning | Upgrade installation, no access letter displayed. |
| 修订 / After | `更新(&D)` |
| 新意英释 / New meaning | Update, with D as the access key. |

原文标在 Update 的 d 上。动作名称和字母一起还原，不能一律取首字母。 [逐键对照](CHANGELOG.md#k17)

The source marks the d in Update. Restoring both the action and the letter avoids assuming the first character is the mnemonic. [Change entry](CHANGELOG.md#k17)

<a id="r70"></a>

## 跟进英文访问键变更 / Following a changed mnemonic

`tray.TOOLKITDLG_BUTTON_EXIT`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `E&xit Windhawk` |
| 原简中 / Before | `(&E)退出Windhawk` |
| 原意英释 / Old meaning | Exit Windhawk using E. |
| 修订 / After | `退出 Windhawk(&X)` |
| 新意英释 / New meaning | Exit Windhawk using X. |

早期英文将标记放在 E 前，后来移至 x。原简中仍保留 E，现按当前版本使用 X。 [逐键对照](CHANGELOG.md#k70) · [4760e04](https://github.com/ramensoftware/windhawk-translate/commit/4760e04fe76aba954eeea9ccd4aa29f236a89c15)

English moved the marker from E to x. The earlier Chinese kept E and now follows X. [Change entry](CHANGELOG.md#k70) · [4760e04](https://github.com/ramensoftware/windhawk-translate/commit/4760e04fe76aba954eeea9ccd4aa29f236a89c15)

<a id="r336"></a>

## 跟进英文指代变化 / Following a change in subject

`app.modDetails.changes.title`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Source code changes` |
| 原简中 / Before | `新版本更新内容` |
| 原意英释 / Old meaning | What’s new in the new version |
| 修订 / After | `源代码差异` |
| 新意英释 / New meaning | Source code differences |

英文从 Latest Version Changes 改为 Source Code Changes。用户在这里比较代码，发布说明另有入口。 [逐键对照](CHANGELOG.md#k336) · [3671bb5](https://github.com/ramensoftware/windhawk-translate/commit/3671bb5720ad95c9c46b60559c5e50f36c8e2f96)

The heading changed from Latest Version Changes to Source Code Changes. This view compares code. Release notes have their own entry. [Change entry](CHANGELOG.md#k336) · [3671bb5](https://github.com/ramensoftware/windhawk-translate/commit/3671bb5720ad95c9c46b60559c5e50f36c8e2f96)

<a id="r453"></a>

## 补回原文新增的行为 / Restoring behavior added to the source

`app.settings.updates.description`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Automatically check for and notify about new versions of Windhawk and installed mods.` |
| 原简中 / Before | `定期检查最新版本的Windhawk和模组` |
| 原意英释 / Old meaning | Periodically check for the latest Windhawk and mod versions. |
| 修订 / After | `自动检查 Windhawk 和已安装模组的更新，发现新版本时发出通知。` |
| 新意英释 / New meaning | Automatically check Windhawk and installed mods and notify users of new versions. |

英文新增通知行为。明确检查已安装的模组，并写出发现更新后的结果。 [逐键对照](CHANGELOG.md#k453) · [3671bb5](https://github.com/ramensoftware/windhawk-translate/commit/3671bb5720ad95c9c46b60559c5e50f36c8e2f96)

English added notifications. The revision identifies installed mods and states what follows when updates are found. [Change entry](CHANGELOG.md#k453) · [3671bb5](https://github.com/ramensoftware/windhawk-translate/commit/3671bb5720ad95c9c46b60559c5e50f36c8e2f96)

<a id="r120"></a>

## 按操作结果选词 / Naming the result of an action

`app.mod.fork`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Fork` |
| 原简中 / Before | `克隆` |
| 原意英释 / Old meaning | Clone |
| 修订 / After | `创建副本` |
| 新意英释 / New meaning | Create a copy |

操作生成独立 ID 的本地模组。“分支”容易让人想到同一仓库内的开发线，“克隆”也容易被理解为复制仓库。开发工具提示沿用按钮措辞。 [逐键对照](CHANGELOG.md#k120) · [Fork](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-core/ui/src/commands/dev/fork.rs#L1-L8)

The result is a local mod with its own ID. “Branch” suggests a line of development and “clone” can imply copying a repository. The tools prompt repeats the button wording. [Change entry](CHANGELOG.md#k120) · [Fork](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-core/ui/src/commands/dev/fork.rs#L1-L8)

<a id="r204"></a>

## 明确持续设置的作用范围 / Defining a persistent option

`app.modDetails.updates.disableAll`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Never offer updates` |
| 原简中 / Before | `不再提示更新` |
| 原意英释 / Old meaning | Stop notifying me about updates. |
| 修订 / After | `不再主动提供更新` |
| 新意英释 / New meaning | Stop proactively offering updates. |

与 #116 对照后核对了版本菜单。关闭的是此模组的常规更新入口，用户仍可手动选择版本。作者也仍能发布新版。 [逐键对照](CHANGELOG.md#k204) · [#116](https://github.com/ramensoftware/windhawk-translate/pull/116)

Comparison with #116 prompted a menu check. The normal offer for this mod disappears. Users can still choose a version manually and authors can still publish updates. [Change entry](CHANGELOG.md#k204) · [#116](https://github.com/ramensoftware/windhawk-translate/pull/116)

<a id="r234"></a>

## 按触发条件描述状态 / Describing the trigger

`app.modDetails.settings.hotkeyNotRecorded`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Not a recorded shortcut` |
| 原简中 / Before | `快捷键未通过录制设置` |
| 原意英释 / Old meaning | The shortcut was not set by recording. |
| 修订 / After | `当前值不符合快捷键的存储格式` |
| 新意英释 / New meaning | The current value does not match the shortcut storage format. |

控件检查已有值能否解析为按键组合。手动选择也可能产生合规值。另一个提示才处理无法开始记录的情况。 [逐键对照](CHANGELOG.md#k234) · [Editor](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/mod-details/tabs/settings/ModDetailsSettings.View.tsx#L2637-L2646) · [Capture](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/mod-details/tabs/settings/useModSettingsEditor.tsx#L372-L393)

The control checks whether the stored value can be parsed as a key combination. Manual selection can also produce a valid value. Failure to start capture has a separate message. [Change entry](CHANGELOG.md#k234) · [Editor](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/mod-details/tabs/settings/ModDetailsSettings.View.tsx#L2637-L2646) · [Capture](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/mod-details/tabs/settings/useModSettingsEditor.tsx#L372-L393)

<a id="r475"></a>

## 避免添加额外条件 / Avoiding an extra condition

`app.settings.requireElevation.description`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Windhawk requires administrator rights, but for a single-user computer, getting the UAC prompt every time can be annoying, so Windhawk bypasses it. Enable this option to require UAC elevation for running Windhawk.` |
| 原简中 / Before | `Windhawk需要管理员权限，但当您电脑只有一个账户时，每次都弹出用户账户控制（UAC）或许很影响您的正常使用，所以Windhawk选择绕过它。启用此选项可在运行Windhawk时要求用户账户控制（UAC）提升权限。` |
| 原意英释 / Old meaning | Windhawk needs administrator rights, but when your computer has only one account, repeated User Account Control (UAC) prompts may disrupt normal use, so Windhawk bypasses them. Enable this option to require UAC elevation when running Windhawk. |
| 修订 / After | `Windhawk 需要管理员权限才能运行。在单用户电脑上，每次启动时都弹出用户帐户控制（UAC）提示可能会造成打扰，因此 Windhawk 默认跳过该提示。开启此选项后，启动 Windhawk 时需通过 UAC 提升权限。` |
| 新意英释 / New meaning | Windhawk needs administrator rights to run. On a single-user computer, a User Account Control (UAC) prompt at every launch may be disruptive, so Windhawk skips it by default. Enable this option to require UAC elevation at launch. |

原文描述使用环境，没有给出注册帐户数。说明中保留运行权限、默认跳过提示和开启后的提权要求。 [逐键对照](CHANGELOG.md#k475) · [Setting](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/settings/Settings.tsx#L410-L428) · [Maintainer discussion](https://github.com/ramensoftware/windhawk/issues/108#issuecomment-1741873414)

The source describes a usage setting without specifying an account count. The description retains the required privileges, the default prompt behavior and the effect of enabling elevation. [Change entry](CHANGELOG.md#k475) · [Setting](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/settings/Settings.tsx#L410-L428) · [Maintainer discussion](https://github.com/ramensoftware/windhawk/issues/108#issuecomment-1741873414)

<a id="r480"></a>

## 明确等待的对象 / Identifying what is delayed

`app.settings.modInitDialogDelay.title`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Mod initialization dialog delay` |
| 原简中 / Before | `Mod初始化对话延迟` |
| 原意英释 / Old meaning | Mod initialization dialog delay |
| 修订 / After | `模组初始化窗口显示延迟` |
| 新意英释 / New meaning | Delay before the mod initialization window appears |

等待时间从初始化开始计算，延迟的是进度窗口出现的时间。毫秒单位在说明中。 [逐键对照](CHANGELOG.md#k480)

The interval starts when initialization begins and controls when progress appears. The description supplies milliseconds. [Change entry](CHANGELOG.md#k480)

<a id="r406"></a>

## 提高符号键的辨识度 / Making a punctuation key legible

`app.modSearch.placeholderWithHint`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Search for mods... type '/' to focus` |
| 原简中 / Before | `搜索您想要的模组... 按 / 键聚焦` |
| 原意英释 / Old meaning | Search for the mod you want… Press / to focus. |
| 修订 / After | `搜索模组…（按「/」键进入搜索框）` |
| 新意英释 / New meaning | Search mods… (Press 「/」 to enter the search box.) |

校对时采用 keflag 在 #116 中标出斜杠的直角引号。小字号下便于识别单键，动作按实际焦点去向写明。 [逐键对照](CHANGELOG.md#k406) · [Search field](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/mods-browser/ModsBrowserLocal.tsx#L315-L320) · [#116](https://github.com/ramensoftware/windhawk-translate/pull/116/commits/5620ec629741c151dde7fc3e96492bf4062cac3e)

The corner brackets follow keflag’s notation in #116. They help distinguish the key at small sizes. The hint names the field that receives focus. [Change entry](CHANGELOG.md#k406) · [Search field](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/mods-browser/ModsBrowserLocal.tsx#L315-L320) · [#116](https://github.com/ramensoftware/windhawk-translate/pull/116/commits/5620ec629741c151dde7fc3e96492bf4062cac3e)

<a id="r444"></a>

## 适度扩大邀请范围 / Broadening an invitation

`app.settings.language.contribute`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `<0>Contribute a new translation</0>.` |
| 原简中 / Before | `<0>协助我们贡献您的翻译</0>.` |
| 原意英释 / Old meaning | Help us contribute your translation. |
| 修订 / After | `<0>参与翻译</0>。` |
| 新意英释 / New meaning | Contribute to translations. |

英文强调新增译文。入口也提供改进现有翻译的途径，中文因此放宽了 new 的限制。网站使用相同邀请语。 [逐键对照](CHANGELOG.md#k444) · [Translation link](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/settings/Settings.tsx#L244-L254)

English emphasizes a new translation. The destination also supports revisions, so the invitation includes both. The website uses the same wording. [Change entry](CHANGELOG.md#k444) · [Translation link](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/settings/Settings.tsx#L244-L254)

<a id="r195"></a>

## 调整信息顺序 / Changing information order

`app.modDetails.header.processes.tooltip.customListsNote`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Custom process inclusion/exclusion lists were defined for this mod in the Advanced tab` |
| 原简中 / Before | `已在“高级”选项卡中为此模组定义了自定义进程包含/排除列表` |
| 原意英释 / Old meaning | In Advanced, custom process inclusion/exclusion lists were defined for this mod. |
| 修订 / After | `已为此模组自定义进程包含列表或排除列表（在“高级”选项卡中设置）` |
| 新意英释 / New meaning | Custom inclusion or exclusion lists were set for this mod (in Advanced). |

先交代生效的规则，再给出设置位置。与相邻的通配符提示保持一致。 [逐键对照](CHANGELOG.md#k195)

State the active rule before its location, matching the adjacent wildcard tooltip. [Change entry](CHANGELOG.md#k195)

<a id="r520"></a>

## 并列呈现操作后果 / Presenting consequences in parallel

`app.settings.userData.alreadyInstalled`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Already installed - importing it replaces its current settings and configuration: checked parts take the archive's values, and unchecked parts reset to the mod's defaults.` |
| 原简中 / Before | `此模组已安装，导入会替换当前设置和配置。勾选的部分使用备份中的值，未勾选的部分恢复为模组默认值。` |
| 原意英释 / Old meaning | Already installed, importing replaces settings and configuration. Checked parts use backup values, unchecked parts return to defaults. |
| 修订 / After | `此模组已安装。导入会覆盖当前的设置和配置。勾选的部分从备份中还原，未勾选的部分重置为模组默认值。` |
| 新意英释 / New meaning | Already installed. Import overwrites settings and configuration. Checked parts come from the backup and unchecked parts reset to mod defaults. |

两版都写了默认值。把已安装状态单列成句，用“覆盖”点明导入对当前设置的影响。此处英文未改。 [逐键对照](CHANGELOG.md#k520)

Both translations mention defaults. The revision gives the installation status its own sentence and uses “overwrite” to clarify what happens to current settings. English is unchanged. [Change entry](CHANGELOG.md#k520)

<a id="r467"></a>

## 补齐缺失的风险提示 / Supplying a missing warning

`app.settings.showExternalMods.warningResponsibility`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `You are responsible for any external mod you install. Install only mods whose authors you trust with your computer.` |
| 原简中 / Before | ∅ |
| 原意英释 / Old meaning | No Chinese text. |
| 修订 / After | `您需对自己安装的每个外部模组负责。除非您信任作者并愿意让其代码在您的电脑上运行，否则请勿安装该作者的模组。` |
| 新意英释 / New meaning | You are responsible for each external mod you install. Unless you trust the author and are willing to run their code on your computer, do not install their mods. |

显示外部模组的确认框先说明权限，再由用户判断是否安装。“请勿”保留原文的限制语气。 [逐键对照](CHANGELOG.md#k467) · [Confirmation](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/settings/ShowExternalMods.tsx#L35-L51)

The confirmation first explains privileges and leaves the installation decision to the user. The direct warning preserves the force of “Install only”. [Change entry](CHANGELOG.md#k467) · [Confirmation](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/settings/ShowExternalMods.tsx#L35-L51)

<a id="r166"></a>

## 说明随回复提交的信息 / Identifying what a reply includes

`app.mod.reviews.form.reply.version`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `Replying with version {{version}} installed` |
| 原简中 / Before | `使用已安装的版本 {{version}} 回复` |
| 原意英释 / Old meaning | Reply using installed version {{version}}. |
| 修订 / After | `回复将附带当前安装的版本号：{{version}}` |
| 新意英释 / New meaning | Your reply will include the currently installed version number: {{version}}. |

原译容易读成操作指令。回复表单会一并提交版本号。“当前”说明这是回复者现在安装的版本，可能与原评价所针对的版本不同。 [逐键对照](CHANGELOG.md#k166) · [ModReviewForm](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/shared/reviews/ModReviewForm.tsx#L186-L198)

The old wording reads like an instruction. The form sends the version number with the reply. “Currently” identifies the version installed by the person replying, which can differ from the version reviewed. [Change entry](CHANGELOG.md#k166) · [ModReviewForm](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/shared/reviews/ModReviewForm.tsx#L186-L198)

<a id="r562"></a>

## 明确取消操作的影响 / Clarifying the effect of cancellation

`app.settings.userData.import.abortedSubtitle`

| 项目 / Item | 文本 / Text |
|---|---|
| 英文 / Source | `The import was canceled after {{done}} of {{total}} mods. The rest were not imported. Anything already installed was kept.` |
| 原简中 / Before | `导入在处理完 {{done}} 个模组后取消，共 {{total}} 个。其余模组未导入，已安装的内容予以保留。` |
| 原意英释 / Old meaning | Import canceled after processing {{done}} of {{total}} mods. The rest were not imported. Already installed content was kept. |
| 修订 / After | `导入已取消，已处理 {{done}} 个模组，共 {{total}} 个。其余模组未导入。取消前所做的更改未撤销。` |
| 新意英释 / New meaning | Import canceled. Processed {{done}} of {{total}} mods. The rest were not imported. Changes made before cancellation were not undone. |

导入先应用设置，再处理模组。取消前已写入的应用设置、已完成的安装和覆盖仍然生效。进度用“已处理”，包括跳过和失败的项目。 [逐键对照](CHANGELOG.md#k562) · [ImportModal](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/settings/userData/ImportModal.tsx#L872-L895)

The import applies app settings before processing mods. Cancellation leaves the applied app settings and completed mod installs and overwrites in effect. “Processed” includes skipped and failed items. [Change entry](CHANGELOG.md#k562) · [ImportModal](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/settings/userData/ImportModal.tsx#L872-L895)

[回目录](#index) · [Index](#index)

[返回 PR 正文](https://github.com/ramensoftware/windhawk-translate/pull/129) · [术语](../GLOSSARY.md) · [规范](../STYLE-GUIDE.md) · [理由](REVISION-REPORT.md) · [明细](CHANGELOG.md) · [核验](QA.md)

[Back to PR](https://github.com/ramensoftware/windhawk-translate/pull/129) · [Glossary](../GLOSSARY.md) · [Style](../STYLE-GUIDE.md) · [Rationale](REVISION-REPORT.md) · [Changes](CHANGELOG.md) · [QA](QA.md)
