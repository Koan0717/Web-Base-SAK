# 11-3. データ型とデバッグ関数

## 概要
PHPにおけるデータ型の分類（スカラー型・複合型）と、画面出力や変数のデバッグに用いる基本関数（`echo`、`print`、`var_dump`、`print_r`）の違いと使い方を学びます。

---

## スライド内容

### ページ 1: 11. PHPプログラミング（1）
11章全体の目次と学習内容。

### ページ 2〜3: PHPでのデータ型（スカラー型・複合型）
PHPでは型の定義宣言は不要だが、以下の代表的なデータ型がある。

- **スカラー型**
  - 整数型 (`integer`): `1`, `5`, `-125`, `300` など小数点を持たない整数
  - 浮動小数点型 (`float`, `double`): `1.23`, `-5.2458` など小数以下の数値
  - 文字列型 (`string`): `"あいうえお"`, `"abcde"` などの文字列
  - 論理型 (`boolean`): `TRUE` または `FALSE`（大文字・小文字を区別しない）
- **複合型**
  - オブジェクト型 (`object`): `new` 命令によりオブジェクトのインスタンスを作成
  - 配列型 (`array`): `array` 関数（または `[]`）により指定された配列

### ページ 4: echo関数とprint関数
- `void echo ( string [, string ... ] )`: カンマ区切りで複数文字列を出力可能。戻り値なし。
- `int print ( string )`: 引数は1つのみ。戻り値として常に `1` を返す。

### ページ 5〜7: var_dump関数とprint_r関数
- `var_dump(変数)` は `print_r(変数)` の詳細版で、構造と値だけでなく型やサイズ、オブジェクトのクラス名も表示する。

```php
<?php
// Sample12.php
$a = 100; $b = 3.14; $c = "Hello"; $d = true;
var_dump($a); // int(100)
var_dump($b); // float(3.14)
var_dump($c); // string(5) "Hello"
var_dump($d); // bool(true)

// Sample13.php
$arr = ["apple", "orange", "banana"];
var_dump($arr);
// array(3) { [0]=> string(5) "apple" [1]=> string(6) "orange" [2]=> string(6) "banana" }
print_r($arr);
// Array ( [0] => apple [1] => orange [2] => banana )
?>
```
