# PHP 語言基礎 LLM Wiki

以 PHP 官方中文手冊（基本語法、類型、變數、常數、表達式）為來源，寫給「寫過 Python／C／JavaScript、沒碰過 PHP」的讀者。每一句知識都附出處 ID（例如 `[S2.4]`），可以追回 repo 裡的 [raw/](https://github.com/john92803/php-llm-wiki/tree/main/raw) 原文。

- 教學簡報：[slides/index.html](https://github.com/john92803/php-llm-wiki/blob/main/slides/index.html)（下載後用瀏覽器開啟）
- 流程設計與反思：[Workflow](Workflow)
- 操作紀錄：[log](log)


## Sources

- [S1-basic-syntax](S1-basic-syntax) — S1 基本語法：PHP 標記、嵌入 HTML、分號、註解
- [S2-types](S2-types) — S2 類型：動態型別、null／bool／int／float／string／array、型別轉換
- [S3-variables](S3-variables) — S3 變數：`$`、傳值／引用、作用域、可變變數、超全域變數
- [S4-constants](S4-constants) — S4 常數：`const`／`define()`、魔術常數
- [S5-expressions](S5-expressions) — S5 表達式：指派的值、遞增、比較、三元

## Concepts

### 基本語法
- [php-tags](php-tags) — `<?php`、`<?=`、短標籤、省略結尾 `?>`
- [html-embedding](html-embedding) — 標籤外內容原樣輸出、條件區塊
- [statement-separation](statement-separation) — 分號、`?>` 隱含分號並吃掉換行
- [comments](comments) — `//`、`#`、`/* */`，單行註解遇 `?>` 結束

### 類型
- [type-system](type-system) — 動態型別、內建型別、`var_dump()`／`get_debug_type()`
- [null](null) — 唯一值 null、未定義變數、null 轉其他型別
- [truthy-falsy](truthy-falsy) — 哪些值轉 bool 是 false（`"0"`、空陣列…）
- [integer](integer) — 進位表示、溢位變 float、沒有整數除法運算子
- [float](float) — 精度問題、epsilon 比較、NAN
- [strings](strings) — 位元組字串、單／雙引號、`.` 連接、下標
- [heredoc-nowdoc](heredoc-nowdoc) — 多行字串、結束識別字縮排規則
- [string-interpolation](string-interpolation) — `$var`、`{$expr}` 插值
- [arrays](arrays) — 有序映射、key 強制轉換、`unset()` 不重建索引、複製語意
- [type-juggling](type-juggling) — 依上下文自動轉換、強制轉型

### 變數
- [variables](variables) — `$`、名稱區分大小寫、傳值 vs 引用、未定義變數
- [variable-scope](variable-scope) — 函式看不到全域變數、`global`、`$GLOBALS`、`static`
- [variable-variables](variable-variables) — `$$a`、`${$a[1]}`
- [superglobals](superglobals) — 每個作用域都可用的預定義陣列

### 常數
- [constants](constants) — `const` vs `define()`、不加 `$`、未定義常數丟 Error
- [magic-constants](magic-constants) — `__LINE__`、`__FILE__`、`__DIR__`、`__FUNCTION__`

### 表達式
- [expressions](expressions) — 指派是表達式、前／後遞增、`==` vs `===`、三元
