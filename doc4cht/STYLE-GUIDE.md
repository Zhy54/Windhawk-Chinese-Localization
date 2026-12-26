# Windhawk 繁中翻譯指引 / Traditional Chinese style guide

[術語表 / Glossary](GLOSSARY.md) · [zh-TW #132](https://github.com/ramensoftware/windhawk-translate/pull/132)

本指引適用於 Windhawk 2.0 Beta 1 的台灣繁體中文介面。以[英文原文](https://github.com/ramensoftware/windhawk-translate/blob/7fd5e1b9e5a491aa1de847cd217e4ae1106e30b9/en.yml)為準，參照 [#129](https://github.com/ramensoftware/windhawk-translate/pull/129) 已通過審閱的簡中譯文，調整字形、台灣慣用語和功能名稱。

This guide covers the Traditional Chinese interface for Taiwan. The English strings determine the meaning. The reviewed Simplified Chinese translation in #129 serves as a reference for terminology and phrasing.

## 原文範圍與語氣 / Meaning and tone

| 繁體中文（台灣） | English |
|---|---|
| 鍵名、註解和相鄰文字可協助判斷詞義。原文省略的對象，中文讀起來自然就照樣省略。例如 `Reviewing version {{version}}` 譯為 `正在評論的版本：{{version}}`。 | Use keys, notes and nearby strings to resolve ambiguity. Keep implied objects implicit where the Chinese reads naturally. The version label leaves the mod implicit. |
| 按鈕用簡短的動作，如「更新模組」。狀態直接說明結果，區分「已更新」、「未更新」和「失敗」。需要直接稱呼使用者時用「您」。 | Use short verbs for actions. Distinguish “Updated”, “Not updated” and “Failed”. Use 您 for direct address. |
| 保留條件、否定、數量和警告的強弱。以 `如果處理程序排除清單是空的，包含清單就不會生效。` 為例，空的是排除清單，失效的是包含清單。 | Preserve conditions, negatives, quantities and the force of warnings. An empty exclusion list makes the inclusion list ineffective. Keep the roles of the lists clear. |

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
