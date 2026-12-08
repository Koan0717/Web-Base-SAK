# 📘 LAMP講座 基礎 / 12-2. 文字列関数 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/12-02-string-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第7回まとめ](../by-lesson/lesson-07.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] substr関数の利用方法
- [ ] implode, explode関数の利用方法
- [ ] date関数の基本的な利用方法
- [ ] ユーザ定義関数の定義と実行

## 📌 単元要約

PHPで頻繁に使われる基本的な文字列操作関数（strlen, strstr, substr, str_replace, explode, implode）の構文・引数・戻り値と実例を学ぶ単元です。長さの取得、検索、部分切り出し、置換、区切り文字での配列分割、配列要素の文字列連結まで一通り扱います。マルチバイト文字を扱う場合の `mb_*` 関数についても補足されています。

## 📝 要点サマリー

- strlen() は文字列の長さをバイト数で返す（文字数で調べる場合は mb_strlen() を使用）
- strstr() は指定文字列が最初に現れる位置以降の文字列を返し、見つからない場合は false を返す
- substr() は開始位置（0始まり、負の値で末尾から）と長さで文字列の一部を切り出す
- str_replace() は検索文字列を置換文字列に置き換え、第4引数に置換回数を格納でき、配列にも使える
- explode() は区切り文字列で文字列を分割して配列を返し、limit で要素数の上限を指定できる
- implode() は配列の各要素を指定の連結文字列でつないで1つの文字列にする

## 💻 重要コマンド・コード例

**ページ2（12. 2. 文字列関数）**

```
strlen ( string )
```

**ページ3（12. 2. 文字列関数）**

```
strstr ( haystack, needle, [before_needle] )
```

**ページ4（12. 2. 文字列関数）**

```
<?php
$email = "sample@example.com";
$domain = strstr($email, "@");
if ($domain !== false) {
    echo "ドメインは【{$domain}】です";
} else {
    echo "ドメイン情報が見つかりません";
}
?>
```

**ページ5（12. 2. 文字列関数）**

```
substr ( string, start, [length] )
```

**ページ6（12. 2. 文字列関数）**

```
<?php
$str = "abcdefghijk";
echo substr($str, 4);
echo "<hr>";
echo substr($str, 4, 3);
echo "<hr>";
echo substr($str, -4);
?>
```

**ページ7（12. 2. 文字列関数）**

```
str_replace ( search, replace, subject, [count] )
```

**ページ8（12. 2. 文字列関数）**

```
<?php
// 基本の使い方
$a = str_replace("_", "-", "abc_def_ghi");
echo $a;

echo "<hr>";
// countを使う例
$b = str_replace("_", "", "abc_def_ghi", $count);
echo $b;
echo "<br>\n";
echo $count;

echo "<hr>";
// 配列を使う例
$b = str_replace("banana", "melon", ["apple", "banana", "orange"]);
print_r($b);
?>
```

**ページ9（12. 2. 文字列関数）**

```
explode( delimiter, string, [limit] )
```

**ページ10（12. 2. 文字列関数）**

```
<?php
$str = "apple,banana,orange";

// limitナシ
$arr1 = explode(",", $str);
print_r($arr1);

echo "<hr>";

// limitアリ
$arr2 = explode(",", $str, 2);
print_r($arr2);

echo "<hr>";

// 区切り文字が無い
$arr3 = explode(":", $str);
print_r($arr3);
?>
```

**ページ11（12. 2. 文字列関数）**

```
implode( glue, piecies )
```

**ページ12（12. 2. 文字列関数）**

```
<?php
$arr = ["aaa", "bbb", "ccc"];

// ハイフンで連結
$str1 = implode("-", $arr);
echo $str1;
echo "<hr>";

// そのまま連結(空文字列で連結)
$str2 = implode("", $arr);
echo $str2;
echo "<hr>";

// できるけど公式ドキュメントでは非推奨
// $str3 = implode($arr, "-");
// echo $str3;
?>
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| strlen() | 文字列の長さをバイト数で返す関数。文字数で数える場合は mb_strlen() を使用する。 |
| mb_strlen() | マルチバイト文字列（日本語など）の文字数を調べる関数。 |
| strstr() | 文字列の中で指定文字列が最初に現れる位置以降を返す関数。見つからない場合は false。 |
| substr() | 文字列の開始位置（0始まり）と長さから一部を切り出して返す関数。マルチバイト対応は mb_substr()。 |
| str_replace() | 対象文字列（または配列）内の検索文字列を指定の文字列に置換する関数。 |
| explode() | 文字列を指定の区切り文字列（delimiter）で分割し、配列として返す関数。 |
| implode() | 配列の各要素を指定の連結文字列（glue）で連結し、1つの文字列として返す関数。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
