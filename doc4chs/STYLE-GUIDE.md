# Windhawk 简中翻译规范 / Simplified Chinese style guide

[返回 PR 正文](https://github.com/ramensoftware/windhawk-translate/pull/129) · [术语](GLOSSARY.md) · [规范](STYLE-GUIDE.md) · [理由](PR_129/REVISION-REPORT.md) · [明细](PR_129/CHANGELOG.md) · [核验](PR_129/QA.md)

[Back to PR](https://github.com/ramensoftware/windhawk-translate/pull/129) · [Glossary](GLOSSARY.md) · [Style](STYLE-GUIDE.md) · [Rationale](PR_129/REVISION-REPORT.md) · [Changes](PR_129/CHANGELOG.md) · [QA](PR_129/QA.md)

以下为 2.0 Beta 1 简中修订采用的做法。上游要求见[贡献说明](https://github.com/ramensoftware/windhawk-translate/blob/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9/README.md)。用词见[术语表](GLOSSARY.md)。

These conventions apply to the 2.0 Beta 1 Simplified Chinese revision. See the [contribution guide](https://github.com/ramensoftware/windhawk-translate/blob/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9/README.md) for upstream requirements and the [glossary](GLOSSARY.md) for terminology.

- [1　判断文本出现的位置](#s1) / [Identifying the UI context](#s1)
- [2　条件、范围与语气](#s2) / [Conditions, scope and tone](#s2)
- [简繁对照时保留的译法](#context) / [Wording to retain across locales](#context)
- [3　称呼、句式与标点](#s3) / [Address, sentences and punctuation](#s3)
- [4　间距与专名](#s4) / [Spacing and names](#s4)
- [5　访问键和文件格式](#s5) / [Access keys and file format](#s5)

<a id="s1"></a>

## 1　判断文本出现的位置 / Identifying the UI context

| 中文 | English |
|---|---|
| 按钮写操作，状态写当前情况，确认框写决定及后果。例如“移除模组”“未加载”“确定要移除此模组吗？” | Use actions on buttons, the current state in status text and decisions with consequences in confirmations. Examples include “Remove mod”, “Unloaded” (未加载, currently not loaded) and “Are you sure you want to remove this mod?” |
| 标题和说明连读。“始终在本地编译模组”概括开关作用，服务器上有预编译文件时的默认行为放在说明中。若标题单独出现，先核对界面。 | Read the label and description together. “Always compile mods locally” names the action. The description explains the default when precompiled files are available. Verify the layout if the label appears alone. |
| 并排检查相邻的否定选项。“不自动显示工具箱”控制窗口何时出现，“禁用工具箱快捷键”控制按键注册。分别核对开启后的效果。 | Check neighboring negative switches together. “Don’t automatically show the toolkit” controls when the window appears. “Disable the toolkit shortcut” controls registration. Verify what enabling each switch does. |

<a id="s2"></a>

## 2　条件、范围与语气 / Conditions, scope and tone

| 英文线索 / Cue | 中文 | English |
|---|---|---|
| recommended | 用“推荐”，保留建议强度。 | Use 推荐 (“recommended”) at the original strength. |
| at least / at most | “不小于 / 不大于”包含边界值。 | Use 不小于 / 不大于 to include the endpoints. |
| available | 交代可用的对象，如“如果 Windhawk 服务器上有模组的预编译二进制文件”。 | Identify what is available, e.g. “if the Windhawk server has precompiled binaries for the mod”. |
| this mod / current user | “此模组”“当前用户”保留设置生效的范围。 | Retain 此模组 and 当前用户 to identify the affected mod or user. |
| canceled after | “已处理”计进度，成功数另看结果。取消前所做的更改包括已写入的应用设置。 | 已处理 counts processed items. Successes are reported separately. Changes made before cancellation include app settings already applied. |
| this version | 安装提示按当前页面标明是模组库版本还是外部版本，并写清替换方向。 | In installation prompts, identify the version shown on the current page by origin and state which version it replaces. |
| might help | 用“可能有助于”，保留处理效果的不确定性。 | Use 可能有助于 to preserve uncertainty about whether a suggested action will help. |
| Install only… | “除非……否则请勿安装”把选择交给安装者。 | “Unless… do not install” directs the person making the choice. |

用上下文确认对象和词义。若需要额外说明前提、保证或例外，在[源文疑问](PR_129/QA.md#source)中记录，供各语言共同处理。

Use context to resolve references and word senses. Record any extra prerequisite, guarantee or exception in [source questions](PR_129/QA.md#source) for consideration across languages.

<a id="context"></a>

## 简繁对照时保留的译法 / Wording to retain across locales

本轮繁中以 [#129 审阅通过的简中稿](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/003950911ca35fbeddbf620fb0736daadd607a88/zh-CN.yml)为对照。中文把英文被动句改成主动句时，可以点明确定的执行者。指代容易混淆时，也可以写出已有的对象或操作结果。保留的前提是意思准确、不会误导，篇幅与原句相近。键名和注释只帮助判断语境。

For zh-TW, start with the reviewed zh-CN text in #129. Chinese may name a known actor, resolve a reference or state an established consequence when this keeps the text concise and preserves the user's understanding of the action.

[维护者回复及所附 Claude 审阅](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7839296127)和[修订说明](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7844334608)记录了以下取舍。编号按 2.0 Beta 1 排列，后续版本按键名定位。

| 条目与英文线索 | 保留的理由 | Rationale |
|---|---|---|
| 342 · `external.unlisted` | “已不在外部模组列表中”说明从哪个列表移除。只写“列表”可能让人误以为已安装的模组消失了。它仍会运行。 | The external list is the one that lost the entry. The installed mod still runs. |
| 349、351 · `replaceCatalogNote`、`replaceExternalNote` | 用“外部版本”和“模组库版本”点明 `this version`。前者在 349 替换后者，351 的方向相反。安装窗口里没有选版本这一步。 | Name the incoming version. In 349 the external version replaces the catalog version. In 351 the reverse happens. |
| 444、632 · `Contribute a new translation` | “参与翻译”同时涵盖新增语言和改进旧译。两处都通往同一个翻译仓库。 | Both links accept new languages and improvements to existing translations. |
| 643 · `Sophisticated mods` | “功能强大的模组”保留赞许语气。“功能复杂”容易让人误以为用起来复杂，与本节强调的易用性冲突。 | Preserve the praise for capable mods without suggesting they are hard to use. |
| 166 · `reply.version` | 回复发布后会显示版本号，维护者确认可用“回复将附带当前安装的版本号”。 | The maintainer confirmed that the posted reply displays the installed version. |
| 146、234、366 | “获票最多”按有帮助的票数排序。快捷键提示针对无法解析的存储值。批量更新的“问题”指有模组更新失败。 | The review checked the vote order, stored shortcut format and batch update failure state against the code. |

维护者另行[澄清了托盘退出和导入范围](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7845877300)。471 的“从托盘退出”和 538 的“所选模组”决定提示的适用范围。对照旧英文时也应保留。

The maintainer clarified that 471 concerns exiting from the tray and 538 concerns only the selected mods. Keep both limits even when checking against the earlier English snapshot.

以下是本项目的中文表达选择。上游审阅没有逐条指定这些写法。

| 用途 | 简中用法 | Project convention |
|---|---|---|
| 015、330–331 · 安装与用户配置 | “此电脑上”交代已安装的位置。复制配置、重新加载模组的执行者都是 Windhawk，写出主语使主动句更顺。 | The computer is where the version is installed. Windhawk copies the configuration and reloads the mod. |
| 303、393、407、436 · 单独出现的标签 | “更新记录”“分组”“搜索框”“外部模组”标明标签指向的对象。393 作为菜单按钮的辅助功能名称，可保留“分组”以说明名称变量的含义。 | The labels identify what they refer to. The group menu's accessible name can identify the group even when read alone. |
| 321、506、428 · 自动处理和排序 | 无效字符由程序移除，无须另行操作。排序中的“最新发布”与“最近更新”区分首发和更新。 | Keep automatic removal and the distinction between publication and update dates while those behaviors hold. |
| 461、463、520、531–532、540 · 开关和导入 | “开启后”说明开关效果。“已提交”指正在等待审核的模组。导入选项写出来源和动作，覆盖警告点明导入时机。 | The switch reveals developer actions. Pending mods have been submitted. Import labels identify the source and the action, and the warning identifies when replacement occurs. |
| 634 · `Get involved` | 官网首页的“参与社区”指下方的 Discord 和 GitHub Discussions 入口。 | The heading introduces community links on the website. |

严格复核时先按键名查看原文、旧译和这里的理由。原文、界面行为和指代未变时，保留已核实的写法。原文有改动，或同一句移到另一处时，重新核对作用对象、条件、范围、责任和后果。原有依据不再成立时再修订。不得据此推断新的保证或操作步骤。

During a strict review, check the key and its rationale before shortening the translation. Revisit the decision when the source, location or behavior changes. Recheck the affected object, conditions, scope, responsibility and outcome.

<a id="s3"></a>

## 3　称呼、句式与标点 / Address, sentences and punctuation

| 中文 | English |
|---|---|
| 直接称呼用“您”。短操作可省主语，如“继续编辑”。报错先说发生了什么，再说下一步。 | Use polite 您 for direct address. Omit the subject in short controls such as “Keep editing”. Give the error first and the next step second. |
| 标题、选项和按钮通常省略句号。完整说明按意思分句，同组输入提示采用一致句式。 | Usually omit final periods on headings, options and buttons. Split descriptions by meaning and use parallel phrasing for adjacent input prompts. |
| 中文正文用全角标点，界面名称用“高级”这样的引号。单个符号键用 `「/」` 突出。组合键 `Ctrl+Win+W` 保留顺序和半角加号。 | Use full-width Chinese punctuation and quote UI names as in “高级” (Advanced). Set off a punctuation key as `「/」`. Keep the order and ASCII plus signs in `Ctrl+Win+W`. |
| 拆句时保持条件与结果相连。设置位置可以后置，如“（在‘高级’选项卡中设置）”。 | Keep conditions with their consequences when splitting sentences. The location can follow in parentheses, e.g. “(configured in the Advanced tab)”. |

### 紧凑界面的省略号 / Ellipses in compact controls

英文 27 处用 `...`。原简中有 18 处 `...`、9 处 `…`。本稿在相同的 27 处统一使用单个 U+2026 `…`，例如“正在加载…”和“导出…”。这是软件界面常见的紧凑写法，比中文正文的六点 `……` 节省空间，同时保留可辨识的提示。

English uses `...` in 27 strings. The previous Chinese used `...` in 18 and `…` in 9. All 27 now use one U+2026 `…`, as in “正在加载…” (Loading…) and “导出…” (Export…). This compact UI convention uses less space than the six dots `……` typical of Chinese prose while keeping the cue recognizable.

<a id="s4"></a>

## 4　间距与专名 / Spacing and names

| 中文 | English |
|---|---|
| 中文与独立英文名、数字、变量之间通常留一个半角空格。如 `退出 Windhawk`、`32 位整数`、`安装 {{mod}}`。中文标点旁不额外加空格。 | Normally separate Chinese from standalone names, numbers and variables with one ASCII space, as in `退出 Windhawk`, `32 位整数` and `安装 {{mod}}`. Avoid extra spaces around Chinese punctuation. |
| 保留 `v{{version}}`、`%d.%01d`、`*.exe` 的内部格式和产品名大小写。界面已插入的分隔符不用重复。 | Preserve the internal formatting of `v{{version}}`, `%d.%01d` and `*.exe` and the capitalization of product names. Omit separators supplied by the control. |
| 同一功能连查菜单、窗口标题、说明和网站。不同语境可用不同译名，如 review 分为评价与审核。 | Check the same action across menus, titles, descriptions and the website. Distinguish senses such as user feedback and moderation for “review”. |

<a id="s5"></a>

## 5　访问键和文件格式 / Access keys and file format

| 中文 | English |
|---|---|
| 上游允许省略访问键。本稿保留 `&` 后的字母，转为大写后置。`&Open Windhawk` → `打开 Windhawk(&O)`。同菜单查重。`Backup & restore` 的 `&` 是连词，译为“备份与还原”。 | Upstream allows omission. Keep the letter after `&` in uppercase at the end, as in `&Open Windhawk` → `打开 Windhawk(&O)`. Check for collisions within a menu. The ampersand in `Backup & restore` means “and”, translated as 与. |
| 保持键名、层级和顺序。分别核对 `$(^NameDA)`、`${VERSION_DISPLAY}`、`%d%%`、`{{count}}`、`<0>…</0>` 与转义。 | Preserve keys, hierarchy and order. Check `$(^NameDA)`, `${VERSION_DISPLAY}`, `%d%%`, `{{count}}`, `<0>…</0>` and escapes separately. |
| 位置参数顺序不变。具名参数可按句法移动，如“正在为 `{{target}}` 编译 `{{mod}}`…”。核实参数指代，标签只包住可点击部分。 | Keep positional arguments in order. Named arguments may move with syntax, as in “正在为 `{{target}}` 编译 `{{mod}}`…” (compiling the mod for the target). Check their roles and wrap only clickable text in link tags. |
| 英文独有的 16 个 `_one` 均有简中 `_other` 对应项，沿用简中结构。保留拼接空格，以 UTF-8、LF 复查解析和差异。 | All 16 English-only `_one` keys have Chinese `_other` counterparts. Keep the Chinese structure and joining spaces. Recheck parsing and the diff using UTF-8 and LF. |

[返回 PR 正文](https://github.com/ramensoftware/windhawk-translate/pull/129) · [术语](GLOSSARY.md) · [规范](STYLE-GUIDE.md) · [理由](PR_129/REVISION-REPORT.md) · [明细](PR_129/CHANGELOG.md) · [核验](PR_129/QA.md)

[Back to PR](https://github.com/ramensoftware/windhawk-translate/pull/129) · [Glossary](GLOSSARY.md) · [Style](STYLE-GUIDE.md) · [Rationale](PR_129/REVISION-REPORT.md) · [Changes](PR_129/CHANGELOG.md) · [QA](PR_129/QA.md)
