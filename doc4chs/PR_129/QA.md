# 核验与待核事项 / Verification and open questions

[返回 PR 正文](https://github.com/ramensoftware/windhawk-translate/pull/129) · [术语](../GLOSSARY.md) · [规范](../STYLE-GUIDE.md) · [理由](REVISION-REPORT.md) · [明细](CHANGELOG.md) · [核验](QA.md)

[Back to PR](https://github.com/ramensoftware/windhawk-translate/pull/129) · [Glossary](../GLOSSARY.md) · [Style](../STYLE-GUIDE.md) · [Rationale](REVISION-REPORT.md) · [Changes](CHANGELOG.md) · [QA](QA.md)

Windhawk 2.0 Beta 1 · `zh-CN.yml` · [翻译基线](https://github.com/ramensoftware/windhawk-translate/tree/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9) · [程序源码](https://github.com/ramensoftware/windhawk/tree/929b711c063b7b976b3e1727bde30dd34823e68c)

Windhawk 2.0 Beta 1 · `zh-CN.yml` · [Translation baseline](https://github.com/ramensoftware/windhawk-translate/tree/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9) · [Application source](https://github.com/ramensoftware/windhawk/tree/929b711c063b7b976b3e1727bde30dd34823e68c)

我逐条审阅了全部 665 条简中，结合源码核对部分控件。AI 辅助拟译、比对、检查和整理文档。下列静态检查已通过。尚未在运行中的 Windhawk 载入本稿。

I reviewed all 665 Chinese strings individually and checked selected controls against the source code. AI helped draft, compare, check and document the translations. The static checks below passed. I have not loaded this file in a running build.

## 静态检查 / Static checks

| 项目 / Check | 中文 | English |
|---|---|---|
| YAML | UTF-8，无 BOM，LF，末尾一个换行。逐层查重并重新解析，未发现重复键。 | UTF-8 without BOM, LF, one final newline. Reparsed and checked every mapping level. No duplicate keys. |
| 键 / Keys | 全部 665 个键的名称和顺序不变，空值由 53 个减至 0 个。 | All 665 keys retain their names and order. Empty translations went from 53 to 0. |
| 复数 / Plurals | 英文 681 键，多出的 16 个 `_one` 均有简中 `_other` 对应项。 | English has 681 keys. Each of the 16 extra `_one` keys has a Chinese `_other` counterpart. |
| 标记 / Tokens | 核对 97 条带标记的文本，保留变量、格式说明符、标签和转义。编译提示沿用先 `{{target}}` 后 `{{mod}}` 的中文语序。 | Checked 97 strings with tokens. Variables, format specifiers, tags and escapes are preserved. The compilation message keeps `{{target}}` before `{{mod}}` in Chinese. |
| 字面值 / Literals | 核对剩余时间前导空格、`%s%s`、`critical.exe`、`*`、`*.exe`。署名和邮箱链接未改。 | Checked the leading space before remaining time, `%s%s`, `critical.exe`, `*` and `*.exe`. Credits and the email link are unchanged. |
| 访问键 / Access keys | 20 个字母均与英文一致。9 个预设控件分组内未发现冲突，实际同屏情况仍待测。 | All 20 letters match English. No conflicts within 9 predefined groups. Actual screen grouping still needs testing. |
| 一致性 / Consistency | 比较 17 组文案，允许链接标签、访问键等外层格式有别，包括设置与网站的翻译入口。 | Compared 17 groups including the translation links in settings and on the website, allowing for wrappers such as tags and access keys. |

与 PR #129 已提交稿相比，复核了 11 条措辞更新。键名、排序、占位符、标签和访问键均核对通过。下表按上游基线统计。 [审阅后续](REVISION-REPORT.md#pr129-follow-up)

The follow-up changes wording in 11 strings compared with the submitted PR. Keys, order, placeholders, tags and access keys passed static checks. The table below uses the upstream baseline. [Review follow-up](REVISION-REPORT.md#pr129-follow-up)

### 变更分布 / Distribution

| 区域 / Area | 原样 / Unchanged | 修订 / Revised | 补译 / Filled | 总数 / Total |
|---|---:|---:|---:|---:|
| 安装程序 / Installer | 4 | 31 | 0 | 35 |
| 托盘和原生窗口 / Tray and native windows | 8 | 33 | 0 | 41 |
| 应用界面，不含网站 / App UI excluding website | 287 | 211 | 53 | 551 |
| 网站 / Website | 23 | 15 | 0 | 38 |
| **总计 / Total** | **322** | **290** | **53** | **665** |

## 实机验证计划 / In-app test plan

| 场景 / Scenario | 中文 | English |
|---|---|---|
| 安装 / Setup | 在安装、维护、降级和卸载各页核对 R、U、D 等键只触发预期操作。下载大小、速度与剩余时间拼接正常。 | On setup, maintenance, downgrade and uninstall pages, check that R, U, D and other keys trigger only the intended action. Verify size, speed and remaining time join correctly. |
| 加载状态 / Load status | 对照从未加载与已从进程中卸载的模组，两种情况均应显示“未加载”。 | Compare a mod that never loaded with one unloaded from a process. Both should show “未加载” (not loaded). |
| 颜色与路径 / Color and path | 清空普通输入框。在 YAML 中分别测试空字符串 `""` 和冒号后留空，确认前者有效，后者报错。 | Clear the regular fields. In YAML, verify that the empty string `""` is accepted and a blank value after the colon is rejected. |
| 回复 / Replies | 让当前安装版本与原评价版本不同，核对回复表单显示和提交的都是当前安装版本。 | Use an installed version different from the one reviewed. Verify the reply form shows and sends the installed version. |
| 工具箱 / Toolkit | 分别操作自动显示和 `Ctrl+Win+W` 两项，核对各自的触发条件与窗口标题。 | Test automatic display and `Ctrl+Win+W` separately. Check each trigger and the window title. |
| 搜索 / Search | 在窄窗口和小字号下确认 `「/」` 清晰且未截断。按斜杠后焦点进入搜索框，提示切换。 | At narrow widths and small font sizes, verify that `「/」` is legible and unclipped. Pressing slash should focus the field and switch the hint. |
| 快捷键 / Shortcuts | 分别测试已有值无法解析、开始记录失败、主动取消。仅开始记录失败时应引导手动输入。 | Test an unparseable saved value, failure to start capture and deliberate cancellation. Only failure to start capture should prompt manual input. |
| 外部模组 / External mods | 连读显示开关、确认框和安装提示。核对换行、按钮、链接范围及“已验证”和“可信”的区别。 | Read the display switch, confirmation and install prompt together. Check wrapping, buttons, link boundaries and the distinction between verified and trusted. |
| 版本替换 / Version replacement | 分别从外部版本和模组库版本的页面打开安装对话框，核对替换方向和原有设置是否保留。 | Open the install dialog from the external and catalog versions in turn. Verify the replacement direction and that existing mod settings are kept. |
| 导入 / Import | 用隔离数据核实已安装模组勾选项取备份值、未勾选项恢复默认值。中途取消，核对进度摘要、已写入的应用设置以及已完成的安装和覆盖是否仍然生效。 | With disposable data for an installed mod, verify checked parts take backup values and unchecked parts reset to defaults. Cancel partway through. Check the progress summary and verify that applied app settings, completed installs and overwrites still stand. |
| 入口 / Links | 核对网站和应用的翻译入口同名，标签和标点各自正确。 | Verify matching translation link labels on the website and in the app, with correct tags and punctuation in each. |

<a id="source"></a>

## 英文范围待核 / Source scope to confirm

| 键 / Key | 中文 | English |
|---|---|---|
| `app.settings.hideTrayIcon.description` | 说明要求退出前关闭此选项，工具箱也有退出入口。请确认该要求是否特指从托盘退出。 | The description requires turning this option off before exiting. The toolkit also offers an exit action. Please confirm whether the requirement applies specifically to exiting from the tray. |
| `app.settings.userData.import.trustDescription` | 警告说文件中所有模组，覆盖提示说所选模组。请确认部分导入时警告应涵盖的范围。 | The warning refers to every mod in the file while the overwrite notice refers to selected mods. Please confirm the intended scope for partial imports. |

两处译文暂时保留英文所述范围。欢迎其他译者和维护者结合实机结果复核。

Both translations retain the scope stated in English for now. Feedback from other translators and maintainers after in-app checks is welcome.

[返回 PR 正文](https://github.com/ramensoftware/windhawk-translate/pull/129) · [术语](../GLOSSARY.md) · [规范](../STYLE-GUIDE.md) · [理由](REVISION-REPORT.md) · [明细](CHANGELOG.md) · [核验](QA.md)

[Back to PR](https://github.com/ramensoftware/windhawk-translate/pull/129) · [Glossary](../GLOSSARY.md) · [Style](../STYLE-GUIDE.md) · [Rationale](REVISION-REPORT.md) · [Changes](CHANGELOG.md) · [QA](QA.md)
