# LAMP講座 基礎 / 11-5. 変数と演算子②

- **教科書**: LAMP講座 基礎
- **シラバス区分**: LAMP基礎
- **対応回次**: 第4回
- **ページ数**: 5 ページ
- **取得日時**: 2026-12-08T07:52:20.829Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/lamp-basics/11-05-variables-and-operators-2.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md)

## 📌 単元の概要

条件分岐などで使用する比較演算子と論理演算子について学びます。値のみを比較する == と型まで厳密に比較する === の違い、PHP7で追加された宇宙船演算子 (<=>)、および論理積 (&&/and)・論理和 (||/or)・排他的論理和 (xor)・否定 (!) の動作と優先順位の注意点を習得します。

---

## 11-5. 変数と演算子②

### ページ 1：11. PHPプログラミング（1）

11.1. PHPの基本文法
11.2. 変数と演算子①
11.3. データ型とデバッグ関数
11.4. 変数と配列
11.5. 変数と演算子②
11.6. 制御構造
11.7. その他の演算子
11.8. 定義済み変数とGET・POST
11.9. 定数
11.10. 外部ファイルの読み込み

【学習内容】
PHPの基本的な記述・構造について学習します。

### ページ 2：11.5. 変数と演算子② - 比較演算子

■比較演算子
左辺の値と右辺の値を比較して、その結果に応じた値を返す演算子です。

比較演算子一覧：
- == : $a == $b （$a と $b が等しい場合は、「TRUE」を返す）
- === : $a === $b （$a と $b が等しく、かつ同じ型である場合は、「TRUE」を返す）
- != : $a != $b （$a と $b が等しくない場合、「TRUE」を返す）
- <> : $a <> $b （$a と $b が等しくない場合、「TRUE」を返す）
- !== : $a !== $b （$a と $b が等しくない、または同じ型でない場合、「TRUE」を返す）
- < : $a < $b （$a が $b より小さい場合、「TRUE」を返す）
- > : $a > $b （$a が $b より大きい場合、「TRUE」を返す）
- <= : $a <= $b （$a が $b より小さいか等しい場合、「TRUE」を返す）
- >= : $a >= $b （$a が $b より大きいか等しい場合、「TRUE」を返す）
- <=> : $a <=> $b （$a が $b より大きい ⇒ 1、等しい ⇒ 0、小さい ⇒ -1。※PHP7より追加された、宇宙船演算子）

### ページ 3：11.5. 変数と演算子② - 比較演算子（サンプル）

■比較演算子
Sample17.php の実行例。
[図解] $a = 10 に対する比較結果：
bool(true) $a == 10
bool(true) $a === 10
bool(true) $a != 15
bool(false) $a <> 10
bool(true) $a !== "10"
bool(true) $a < 15
bool(false) $a > 15
bool(true) $a <= 10
bool(true) $a >= 10
int(-1) $a <=> 15

【参考】
boolean型の値は、数値や文字列に変換される際、「1」や「"1"」と型変換が行われるため、echo では 1が表示されます。（echo $a == 10; → 1）

```
<?php
// Sample17.php
$a = 10;

echo var_dump($a == 10).'$a == 10 <hr>';
echo var_dump($a === 10).'$a === 10 <hr>';
echo var_dump($a != 15).'$a != 15 <hr>';
echo var_dump($a <> 10).'$a <> 10 <hr>';
echo var_dump($a !== "10").'$a !== "10" <hr>';
echo var_dump($a < 15).'$a < 15 <hr>';
echo var_dump($a > 15).'$a > 15 <hr>';
echo var_dump($a <= 10).'$a <= 10 <hr>';
echo var_dump($a >= 10).'$a >= 10 <hr>';
echo var_dump($a <=> 15).'$a <=> 15 <hr>';
?>
```

```
<?php
$a = 10;
echo $a == 10;
?>
```

### ページ 4：11.5. 変数と演算子② - 論理演算子

■論理演算子
TRUEやFALSEに対して論理演算を行うもので、if文などで条件分岐の判定に使われます。

論理演算子一覧：
- $a and $b または $a && $b : 論理積（$a、$bがともにTRUEならTRUE）
- $a or $b または $a || $b : 論理和（$a、$bのどちらかがTRUEならTRUE）
- $a xor $b : 排他的論理和（$a、$bがともにTRUEもしくはFALSEの場合FALSE）
- !$a : 否定（$aがTRUEの場合FALSE、FALSEの場合TRUE）

### ページ 5：11.5. 変数と演算子② - 論理演算子（サンプル）

■論理演算子
Sample18.php の実行例。
[図解] 実行結果：
bool(true) bool(false)
bool(true) bool(false)
bool(true) bool(false)

【参考】
and や or、xor は、「=」の方が優先度が高いため、( ) を使って先に演算をしないと、異なる結果となります。

```
<?php
// Sample18.php
$a = (true and true);
$b = true && false;
var_dump($a, $b);
echo "<hr>";

$c = (false or true);
$d = false || false;
var_dump($c, $d);
echo "<hr>";

$e = (false xor true);
$f = !true;
var_dump($e, $f);
?>
```

