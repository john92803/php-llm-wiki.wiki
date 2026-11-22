| 欄位 | 值 |
|---|---|
| ID | S4 |
| 標題 | 常數 |
| 原文 | [raw/04-constants.md](https://github.com/john92803/php-llm-wiki/blob/main/raw/04-constants.md) |
| 子頁面 | [S4.1, S4.2] |
| fidelity | 2/2 verbatim |
| ingest 日期 | 2026-11-22 |

## 摘要
常數用 `const` 關鍵字或 `define()` 函式定義，一旦定義就不能改變或取消定義 [S4.1]。使用常數時不加 `$`，而且不受變數作用域限制 [S4.1]。另外有一組在編譯時解析、值依使用位置而變的魔術常數，例如 `__LINE__`、`__FILE__` [S4.2]。

## 重點
- `const` 必須寫在最頂層作用域，不能放在函式、迴圈、`if`、`try/catch` 裡；`define()` 沒有這個限制 [S4.1]
- 使用未定義的常數會丟出 Error（PHP 8.0.0 之前會被當成字串）[S4.1]
- 用 `defined()` 檢查常數是否已定義 [S4.1]
- 魔術常數不區分大小寫，在編譯時解析 [S4.2]

## 跟其他語言不同的地方
- 常數和變數在不同的名字空間，`true` 和 `$TRUE` 不同 [S4.1]
- 常數可以在任何地方存取，不管變數作用域 [S4.1]

## 相關概念
[[constants]]、[[magic-constants]]
