# 11-6. 制御構造

## 概要
PHPの分岐処理（`if` / `if-else` / `elseif` / `switch`）、反復処理（`for` / `while` / `do..while` / `foreach`）、および処理の脱出命令（`exit` / `return` / `break` / `continue`）を学びます。

---

## スライド内容

### ページ 1: 11. PHPプログラミング（1）
11章全体の目次と学習内容。

### ページ 2〜4: 分岐処理（if / if-else / elseif）
```php
<?php
$a = 7;
if ($a > 10) {
    echo "10より大きいです";
} elseif ($a > 5) {
    echo "5より大きいです";
} else {
    echo "5以下です";
}
?>
```

### ページ 5〜6: 多重判定処理（switch文）
1つの変数の値に応じて分岐する。各 `case` の末尾に `break;` を書かないと後続の `case` や `default` も実行される。

```php
<?php
$a = 2;
switch($a) {
    case 1: echo "1番目"; break;
    case 2: echo "2番目"; break;
    case 3: echo "3番目"; break;
    default: echo "それ以外";
}
?>
```

### ページ 7〜9: 反復処理（for / while / do..while）
- `for ($i = 1; $i <= 10; $i++)`: 決められた回数の繰り返し。
- `while ($i <= 10)`: 条件が true の間繰り返す（`$i++` を忘れると無限ループ）。
- `do { ... } while ($i < 5);`: 最低1回の実行を保証し、末尾で条件チェック。

### ページ 10〜11: 反復処理（foreach文）
配列・連想配列の要素を1つずつ取り出して処理する。

```php
<?php
// 配列
foreach ($fruits as $f) {
    echo "{$f}<br>\n";
}
// 連想配列
foreach ($arr as $name => $color) {
    echo "{$name} : {$color}<br>\n";
}
?>
```

### ページ 12〜16: 処理の脱出（exit / return / break / continue）
- `exit;`: PHPスクリプト全体の処理を終了する。
- `return;`: 関数処理を終了する。
- `break;`: 最も近いループや `switch` 文を中断して抜ける。
- `continue;`: その回の残りの処理をスキップし、次の繰り返しへ進む。
- `is_numeric($a)`: 数値（または数値形式の文字列）かどうかを判定する関数。
