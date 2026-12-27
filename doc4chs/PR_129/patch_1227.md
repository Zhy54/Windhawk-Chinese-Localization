# 简中补订 / Simplified Chinese follow-up

Windhawk 2.0 Beta 1 · 2026-12-27 · [PR #129](https://github.com/ramensoftware/windhawk-translate/pull/129) · [补订前译文 / Before](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/003950911ca35fbeddbf620fb0736daadd607a88/zh-CN.yml) · [原变更表 / Earlier changes](CHANGELOG.md)

这三条此前沿用了[上游基线](https://github.com/ramensoftware/windhawk-translate/tree/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9)的简中译文。以下按 `zh-CN.yml` 的条目顺序编号。582 和 581 分别来自繁中[第一轮审阅](https://github.com/ramensoftware/windhawk-translate/pull/132#issuecomment-8104242271)和[第二轮审阅](https://github.com/ramensoftware/windhawk-translate/pull/132#issuecomment-8118928550)，334 来自另行复核。

All three strings in [the reviewed revision](https://github.com/Zhy54/Windhawk-Chinese-Localization/commit/003950911ca35fbeddbf620fb0736daadd607a88) matched the upstream Simplified Chinese text. The numbers below follow the Chinese entry order. The [first Traditional Chinese review](https://github.com/ramensoftware/windhawk-translate/pull/132#issuecomment-8104242271) raised the Tauri wording, and the [second review](https://github.com/ramensoftware/windhawk-translate/pull/132#issuecomment-8118928550) flagged the heading above it. A separate check identified the wording in the deletion prompt.

## 334　删除当前用户的模组配置 / Deleting a user’s mod configuration

`app.modDetails.advanced.userScope.deleteConfirm`

| 版本 / Version | 文本 / Text |
| --- | --- |
| [英文 / Source](https://github.com/ramensoftware/windhawk-translate/blob/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9/en.yml#L376) | Are you sure you want to delete the current user's configuration of this mod? Its settings and options will be lost, and the global configuration will be used. |
| [原译 / Before](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/003950911ca35fbeddbf620fb0736daadd607a88/zh-CN.yml#L372) | 确定要删除当前用户对此模组的配置吗？**该用户的**设置和选项将被清除，之后将使用全局配置。 |
| [修订 / After](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/a1b8f5adc4b0ca5c95e301eba83eb5783d35acb8/zh-CN.yml#L372) | 确定要删除当前用户对此模组的配置吗？**该配置中的**设置和选项将被清除，之后将使用全局配置。 |

原译的“该用户的”容易让人以为影响范围更广。改用“该配置中的”承接前一句，明确丢失的设置和选项仅属于这份模组配置。[删除操作](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-core/core/src/services/user_scope.rs#L58-L73)按当前用户和模组定位，删除后使用全局配置。

The revised wording ties “its” to the configuration named in the question. The [delete operation](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-core/core/src/services/user_scope.rs#L58-L73) removes only the current user’s configuration for this mod and leaves the global configuration in use.

## 581　关于页的项目清单 / The “Built with” heading on the About page

`app.about.builtWith.title`

| 版本 / Version | 文本 / Text |
| --- | --- |
| [英文 / Source](https://github.com/ramensoftware/windhawk-translate/blob/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9/en.yml#L682) | Built with |
| [原译 / Before](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/003950911ca35fbeddbf620fb0736daadd607a88/zh-CN.yml#L668) | 使用**以下**项目 |
| [修订 / After](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/d9d939949a252f21c1cf76188e1d423a1a180daf/zh-CN.yml#L668) | 使用**的**项目 |

“使用以下项目”可能读成给用户的操作指令。在[关于页](https://github.com/ramensoftware/windhawk/blob/929b711c063b7b976b3e1727bde30dd34823e68c/src/windhawk-frontend/apps/windhawk-frontend/src/app/panel/about/About.tsx#L140-L165)，这个标题下方列出 Windhawk 开发时用到的几个项目。改用“使用的项目”后，标题直接说明清单内容。[繁中](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/0e02cd67331b63c236f0d16fa933d21b29a6d236/zh-TW.yml#L667)同步改为「使用的專案」。

The old heading could read as an instruction to “use the following projects.” The new heading, “Projects used,” describes the list below it. The [Traditional Chinese heading](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/0e02cd67331b63c236f0d16fa933d21b29a6d236/zh-TW.yml#L667) follows the same pattern.

## 582　Tauri 的 Web 前端 / Applications with a web frontend

`app.about.builtWith.tauri`

| 版本 / Version | 文本 / Text |
| --- | --- |
| [英文 / Source](https://github.com/ramensoftware/windhawk-translate/blob/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9/en.yml#L683) | A framework for building tiny, fast applications with a web frontend |
| [原译 / Before](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/003950911ca35fbeddbf620fb0736daadd607a88/zh-CN.yml#L669) | 用于构建轻量、快速**的 Web 前端应用**的框架 |
| [修订 / After](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/a1b8f5adc4b0ca5c95e301eba83eb5783d35acb8/zh-CN.yml#L669) | 用于构建轻量、快速应用的框架，**前端采用 Web 技术** |

“Web 前端应用”容易被理解为一类应用。采用 [#132 审阅意见](https://github.com/ramensoftware/windhawk-translate/pull/132#issuecomment-8104242271)中的建议，将前端的实现方式放到后半句，保留“轻量、快速”对应用的描述。

“Web 前端应用” can read as a category of applications. The revised wording describes the applications as small and fast, then explains that their frontend uses web technology.

## 补订后的统计 / Updated totals

补订后，原 665 条中保留 317 条、修订 295 条、补译 53 条。另有两条署名链接，变更共 350 项。原变更表的 347 项对应 `0039509`。

After these three edits, 317 of the 665 original entries remain unchanged, 295 have been revised and 53 gaps have been filled. The two credit links bring the total to 350 changes. The earlier list of 347 changes documents `0039509`.
