# 11-10. 外部ファイルの読み込み

## 概要
共通コードを別ファイルに分離して再利用するための外部ファイル読み込み文（`require` / `require_once` / `include` / `include_once`）の違いと使い方を学びます。

---

## スライド内容

### ページ 1: 11. PHPプログラミング（1）
11章全体の目次と学習内容。

### ページ 2〜3: `require` / `include` / `require_once` / `include_once`
- 指定したファイルを読み込み、評価（実行）する。
- **`require` と `include` の違い**:
  - `require`: ファイルが無い等のエラー時に **Fatal Error** となり処理が停止する。
  - `include`: エラー時に **Warning** を出力するが、処理は続行される。
- **`require_once` / `include_once`**:
  - すでに読み込み済みの場合は再読み込みしない。関数の再定義エラーや変数の意図しない再代入を防ぐ。

### ページ 4: 使用例
```php
<?php
// file.php
echo "読み込ませるファイル";
?>
```
```php
<?php
// Sample41.php
require("file.php");
echo "<hr>";
echo "読み込む側のファイル";
?>
```
