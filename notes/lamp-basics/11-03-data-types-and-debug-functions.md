# 📘 LAMP講座 基礎 / 11-3. データ型とデバッグ関数 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/11-03-data-types-and-debug-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第4回まとめ](../by-lesson/lesson-04.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] PHPプログラムの実行
- [ ] 変数定義と出力方法（echo,var_dump...）
- [ ] 文字列結合

## 📌 単元要約

PHPにおけるデータ型の分類（スカラー型：整数・浮動小数点・文字列・論理型、複合型：オブジェクト・配列型）と、画面出力や変数のデバッグに用いる基本関数（echo、print、var_dump、print_r）の違いと使い方を学びます。

## 📝 要点サマリー

- PHPは変数の型宣言が不要だが、内部的にはスカラー型と複合型などのデータ型を持つ。
- スカラー型は integer（整数）、float/double（浮動小数点）、string（文字列）、boolean（論理型：TRUE/FALSE）の4つ。
- 複合型には object（オブジェクト型）と array（配列型）がある。
- 論理型の TRUE / FALSE は大文字・小文字を区別しない。
- echo はカンマ区切りで複数引数を指定でき戻り値がないが、print は引数1つのみで戻り値1を返す。
- var_dump は print_r の詳細版で、値と構造に加えて型・サイズ・クラス名まで表示する。

## 💻 重要コマンド・コード例

**ページ4（11.3. データ型とデバッグ関数 - echo関数とprint関数）**

```
void echo ( string [, string ... ] )
```

**ページ4（11.3. データ型とデバッグ関数 - echo関数とprint関数）**

```
int print ( string )
```

**ページ5（11.3. データ型とデバッグ関数 - var_dump関数とprint_r関数）**

```
void var_dump ( 変数 )
```

**ページ5（11.3. データ型とデバッグ関数 - var_dump関数とprint_r関数）**

```
int print_r ( 変数 )
```

**ページ6（11.3. データ型とデバッグ関数 - スカラー型へのvar_dump使用例）**

```
<?php
// Sample12.php
$a = 100;
$b = 3.14;
$c = "Hello";
$d = true;

var_dump($a);
echo "<hr>";

var_dump($b);
echo "<hr>";

var_dump($c);
echo "<hr>";

var_dump($d);
echo "<hr>";
?>
```

**ページ7（11.3. データ型とデバッグ関数 - 配列へのvar_dumpとprint_r使用例）**

```
<?php
// Sample13.php
$arr = ["apple", "orange", "banana"];

var_dump($arr);
echo "<hr>";
print_r($arr);
?>
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| スカラー型 | 単一の値を持つデータ型の総称。integer、float(double)、string、boolean の4種類。 |
| 複合型 | 複数の値や構造をまとめて扱うデータ型。object（オブジェクト型）と array（配列型）。 |
| boolean (論理型) | 真（TRUE）または偽（FALSE）を表すデータ型。大文字小文字を区別しない。 |
| echo | 文字列を出力する命令。カンマ区切りで複数の引数を指定でき、戻り値は void。 |
| print | 文字列を出力する命令。引数は1つのみで、戻り値として常に 1 (int) を返す。 |
| var_dump() | 変数の値・構造に加えてデータ型やサイズ（バイト数・要素数）、クラス名まで詳細に表示するデバッグ関数。 |
| print_r() | 配列やオブジェクトの構造と値を読みやすく出力するデバッグ関数。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
