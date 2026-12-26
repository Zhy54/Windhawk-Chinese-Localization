# Windhawk 繁中翻譯指引 / Traditional Chinese style guide

[術語表 / Glossary](GLOSSARY.md) · [zh-TW #132](https://github.com/ramensoftware/windhawk-translate/pull/132)

本指引適用於 Windhawk 2.0 Beta 1 的台灣繁體中文介面。依簡中定稿調整字形、台灣慣用語和功能名稱。以[英文原文](https://github.com/ramensoftware/windhawk-translate/blob/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9/en.yml)核對原意與版本變化。請先查閱[沿用簡中定稿的例外](#context)。

This guide covers the Traditional Chinese interface for Taiwan. Adapt the reviewed Simplified Chinese wording for Taiwan and check the English for meaning and changes. See [wording to retain](#context).

## 原文範圍與語氣 / Meaning and tone

| 繁體中文（台灣） | English |
|---|---|
| 鍵名、註解和相鄰文字可協助判斷詞義。原文省略的對象，中文讀起來自然就照樣省略。例如 `Reviewing version {{version}}` 譯為 `正在評論的版本：{{version}}`。 | Use keys, notes and nearby strings to resolve ambiguity. Keep implied objects implicit where the Chinese reads naturally. The version label leaves the mod implicit. |
| 按鈕用簡短的動作，如「更新模組」。狀態直接說明結果，區分「已更新」、「未更新」和「失敗」。需要直接稱呼使用者時用「您」。 | Use short verbs for actions. Distinguish “Updated”, “Not updated” and “Failed”. Use 您 for direct address. |
| 保留條件、否定、數量和警告的強弱。以 `如果處理程序排除清單是空的，包含清單就不會生效。` 為例，空的是排除清單，失效的是包含清單。 | Preserve conditions, negatives, quantities and the force of warnings. An empty exclusion list makes the inclusion list ineffective. Keep the roles of the lists clear. |

<a id="context"></a>

## 沿用簡中定稿的例外 / Wording to retain across locales

本輪以 [#129 通過審閱的簡中稿](https://github.com/Zhy54/Windhawk-Chinese-Localization/blob/003950911ca35fbeddbf620fb0736daadd607a88/zh-CN.yml)為對照。中文把被動句改為主動句時，可寫出確定的執行者。指涉容易混淆時，也可點明原本的對象或操作結果。只要意思準確、讀者不會誤解，且篇幅與原句相近，就保留這些說法。一般短句仍可自然省略。

Start from the reviewed zh-CN translation in #129. Chinese can name a known actor, resolve a reference or state an established consequence when the wording stays concise and preserves the meaning.

以下依據[維護者回覆及所附的 Claude 審閱](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7839296127)與[修訂說明](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7844334608)。編號依 2.0 Beta 1 的順序排列。

| 條目與英文線索 | 保留的理由 | Rationale |
|---|---|---|
| 342 · `external.unlisted` | 「已不在外部模組清單中」說明是哪一份清單。模組仍會執行，只寫「清單」容易讓人誤以為已安裝的模組消失了。 | Only the external listing has disappeared. The installed mod still runs. |
| 349、351 · `replaceCatalogNote`、`replaceExternalNote` | 把 `this version` 寫成實際來源。349 是外部版本取代模組庫版本，351 則相反。安裝視窗中沒有選取版本的步驟。 | State which version replaces which. The user has not selected a version in this dialog. |
| 444、632 · `Contribute a new translation` | 兩個連結都指向翻譯存放庫。「參與翻譯」涵蓋新增語言和改進既有譯文。 | Both links accept new languages and improvements to existing translations. |
| 643 · `Sophisticated mods` | 「功能強大的模組」保留讚許語氣。「複雜」容易讓人以為操作困難，與這段強調的易用性衝突。 | Preserve the praise for capable mods without suggesting they are hard to use. |
| 166 · `reply.version` | 發表的回覆會顯示版本號，維護者確認可明寫「回覆會附上目前安裝的版本號」。 | The maintainer confirmed that a posted reply displays the installed version. |
| 146、234、366 | 「得票最多」依有幫助的票數排序。快速鍵提示針對無法辨識的儲存值。批次更新中的問題指模組更新失敗。 | The review checked the vote order, stored shortcut format and batch update failure state against the code. |

維護者另行[澄清了從系統匣結束程式和匯入的範圍](https://github.com/ramensoftware/windhawk-translate/pull/129#issuecomment-7845877300)。471 的「從系統匣結束」和 538 的「選取的模組」決定提示的適用範圍。對照舊英文時也應保留。

The maintainer clarified that 471 concerns exiting from the tray and 538 concerns only the selected mods. Keep both limits even when checking against the earlier English snapshot.

以下是本專案的中文用語選擇。上游審閱並未逐條指定這些寫法。

| 用途 | 繁中用法 | Project convention |
|---|---|---|
| 015、330–331 · 安裝與使用者組態 | 「這部電腦」交代安裝位置。複製組態、重新載入模組的都是 Windhawk，寫出主詞可讓主動句更自然。 | The computer is where the version is installed. Windhawk copies the configuration and reloads the mod. |
| 303、393、407、436 · 單獨出現的標籤 | 「更新記錄」「群組」「搜尋方塊」「外部模組」可點明對象。393 是選單按鈕的無障礙名稱，讀出「群組」能說明名稱變數的含義。 | These labels identify their objects. The group menu's accessible name can identify the group when read alone. |
| 321、506、428 · 自動處理和排序 | 無效字元由程式移除，使用者不必逐字刪除。「最新發布」和「最近更新」分別表示發布與更新的時間。 | Keep automatic removal and the distinction between publication and update dates while those behaviors hold. |
| 461、463、520、531–532、540 · 開關和匯入 | 「開啟後」說明開關效果。「已提交」指正在等待審核的模組。匯入選項可寫明來源與動作，覆寫警告可點明匯入時機。 | The switch reveals developer actions. Pending mods have been submitted. Import labels can identify both the source and the action. |
| 634 · `Get involved` | 官網首頁的「參與社群」指下方的 Discord 和 GitHub Discussions 入口。 | The heading introduces community links on the website. |

嚴格複核時，先依鍵名查對原文、舊譯與這裡的理由。原文、介面行為和指涉未變時，沿用已核實的說法。若原文變動或同一句移到其他位置，重新確認對象、條件、範圍、責任和後果。原有依據不再成立時再修訂。不得據此推論新的保證或操作步驟。

During a strict review, check the key and its rationale before shortening the translation. Revisit the decision when the source, location or behavior changes. Recheck the affected object, conditions, scope, responsibility and outcome.

## 台灣用語與專名 / Regional usage and names

| 繁體中文（台灣） | English |
|---|---|
| 依用途區分「解除安裝」程式、「移除」模組和從處理程序中「卸載」模組。只顯示載入狀態時，`Loaded` 和 `Unloaded` 分別用「已載入」和「未載入」。 | Distinguish uninstalling a program, removing a mod and unloading it from a process. The two status labels describe whether the mod is loaded. |
| 同一功能在不同頁面沿用相同名稱。例：`Windhawk 工具箱`、`安全模式`、`進階設定`。保留 Windhawk、GitHub、Windows、DebugView 和 Ramen Software 的拼法。 | Reuse feature names across screens. Keep the spelling and capitalization of product, service and company names. |
| 輸入欄位可以「留空」。YAML 的值若是長度為零的字串，寫作「空字串」。 | A form field can be left blank. Use 空字串 for an empty string in YAML. |

## 標點、間距與按鍵 / Punctuation, spacing and keys

| 繁體中文（台灣） | English |
|---|---|
| 中文敘述用全形標點，介面名稱用「」標示，如「進階」分頁。進行中的狀態用一個刪節號字元，如 `正在載入…`。 | Use full-width Chinese punctuation and corner brackets for quoted UI names. Use a single ellipsis character for progress text. |
| 中文與英文名稱、數字之間留半形空格，如 `開啟 Windhawk`、`{{count}} 個模組`。保留 `「/」`、`Ctrl+Win+W` 和範例中的 `*.exe`。 | Separate Chinese text from Latin names and numbers with a space. Preserve literal keys, key combinations and wildcard patterns. |
| 功能表保留存取鍵，在譯文末尾加上大寫字母，如 `&Open Windhawk` 譯為 `開啟 Windhawk(&O)`。同一個功能表內的存取鍵不可重複。`Backup & restore` 中的 `&` 是連接詞，譯為「備份與還原」。 | Put the access key at the end in parentheses, with its original letter in uppercase. Check for duplicates within each menu. In “Backup & restore”, the ampersand means “and”. |

## 變數與檔案格式 / Variables and file format

| 繁體中文（台灣） | English |
|---|---|
| 保留 `$(^NameDA)`、`${VERSION_DISPLAY}` 等變數和 `<0>…</0>` 的標記範圍。具名變數可依語序調整，如 `正在為 {{target}} 編譯 {{mod}}…`。 | Preserve installer variables and the span of each numbered tag. Named variables may move with Chinese word order. |
| 保留位置參數的順序、`%%` 和小數格式。下載進度為 `已下載 %d kB (%d%%)，共 %d kB，速度 %d.%01d kB/s`。後面接續的剩餘時間以一個半形空格開頭。 | Keep positional arguments in order, including the escaped percent sign and decimal format. Retain the leading space before the remaining time. |
| 沿用 `zh-TW.yml` 的鍵名、層級和順序。保留跳脫字元，以 UTF-8 和 LF 儲存。 | Keep the keys, nesting, order and escapes in `zh-TW.yml`. Save as UTF-8 with LF line endings. |
