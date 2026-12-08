# LAMP講座 基礎 / 12-2. 文字列関数

- **教科書**: LAMP講座 基礎
- **シラバス区分**: LAMP基礎
- **対応回次**: 第7回
- **ページ数**: 12 ページ
- **取得日時**: 2026-12-08T07:57:04.254Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/lamp-basics/12-02-string-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md)

## 📌 単元の概要

PHPで頻繁に使われる基本的な文字列操作関数（strlen, strstr, substr, str_replace, explode, implode）の構文・引数・戻り値と実例を学ぶ単元です。長さの取得、検索、部分切り出し、置換、区切り文字での配列分割、配列要素の文字列連結まで一通り扱います。マルチバイト文字を扱う場合の `mb_*` 関数についても補足されています。

---

## 12-2. 文字列関数

### ページ 1：12. PHPプログラミング (2)

12. 1. 関数とは
12. 2. 文字列関数
12. 3. 数値関数
12. 4. 配列関数
12. 5. 日付・時刻関数
12. 6. ユーザー定義関数
12. 7. MYSQLi関数
12. 8. ファイルシステム関数
12. 9. その他の関数

【学習内容】
PHPの基本的な関数について学習します。

### ページ 2：12. 2. 文字列関数

■strlen関数
strlen関数は、文字列の長さを調べる際に使用します。

・構文
strlen ( string )

・引数
| 引数 | 説明 |
| --- | --- |
| string | 長さを調べる文字列 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | int |
| 値の説明 | 引数 string の文字列の長さを、バイト数で返します。バイト数を返すので、半角は1文字1バイト、全角は1文字2バイトです。 |

※サンプルは、Sample42.php があるので割愛。

【補足】 バイト数ではなく、文字数で調べる場合には mb_strlen関数を使います。

```
strlen ( string )
```

### ページ 3：12. 2. 文字列関数

■strstr関数
strstr関数は、文字列が最初に現れる位置を検索する関数で、文字列の中に特定の文字列が含まれているかの確認にも使用します。

・構文
strstr ( haystack, needle, [before_needle] )

・引数
| 引数 | 説明 |
| --- | --- |
| haystack | 元の文字列 |
| needle | 検索する文字列 |
| before_needle | デフォルト false。trueにすると、戻り値が、haystack の中で最初に needle があらわれる箇所より前の部分となる。（省略可能） |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | string |
| 値の説明 | haystack の中で、needleが最初に現れる位置以降の文字列を返します。needleが見つからない場合は、false を返します。 |

【補足】 似ている関数に strpos関数がある。マルチバイト文字の検索はmb_strstr関数。

```
strstr ( haystack, needle, [before_needle] )
```

### ページ 4：12. 2. 文字列関数

■strstr関数の例
Sample44.php
[図解] Sample44.php の実行結果として「ドメインは【@example.com】です」と表示される。

★2行目の$emailの値や、3行目の検索文字列を変えて試してみましょう。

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

### ページ 5：12. 2. 文字列関数

■substr関数
substr関数は、文字列の一部を返す関数です。

・構文
substr ( string, start, [length] )

・引数
| 引数 | 説明 |
| --- | --- |
| string | 元の文字列。 |
| start | 正 ⇒ string の 0 から数えて start番目から始まる文字列を返す。負 ⇒ string の後ろから数えて、start番目から始まる文字列を返す。 |
| length | 正 ⇒ start から length文字数分返す。負 ⇒ string の終端から、文字数分が省略される。 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | string |
| 値の説明 | string の一部を返す。失敗した場合は false を返す。 |

【補足】 バイト数ではなく、文字数で調べる場合には mb_substr関数を使います。

```
substr ( string, start, [length] )
```

### ページ 6：12. 2. 文字列関数

■substr関数の例
Sample45.php
[図解] Sample45.php の実行結果として、区切り線（hr）を挟んで「efghijk」「efg」「hijk」が表示される。

★第2引数や第3引数の値を変えて試してみましょう。

【補足】
start は、string の1文字目を「0」としてカウントしているので、3行目の様に第2引数に4を指定すると、前から5番目の「e」が開始位置となります。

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

### ページ 7：12. 2. 文字列関数

■str_replace関数
str_replace関数は、文字列を置換する関数です。

・構文
str_replace ( search, replace, subject, [count] )

・引数
| 引数 | 説明 |
| --- | --- |
| search | 検索する値 |
| replace | 見つかった search を置き換える値 |
| subject | 置換対象となる文字列 |
| count | 置換した箇所の個数が格納される。変数を渡す |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | string |
| 値の説明 | 置換後の文字列を返す |

【補足】
配列に対しても使用できますが、stringでの説明としています。

```
str_replace ( search, replace, subject, [count] )
```

### ページ 8：12. 2. 文字列関数

■str_replace関数の例
Sample46.php
[図解] Sample46.php の実行結果として、区切り線（hr）を挟んで「abc-def-ghi」「abcdefghi（改行）2」「Array ( [0] => apple [1] => melon [2] => orange )」が表示される。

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

### ページ 9：12. 2. 文字列関数

■explode関数
explode関数は、文字列を指定の文字列で分割した配列を返します。

・構文
explode( delimiter, string, [limit] )

・引数
| 引数 | 説明 |
| --- | --- |
| delimiter | 区切り文字列。 |
| string | 入力文字列。 |
| limit | 配列の要素数を指定します。最後の要素には、string の残りの文字列が全て含まれます。（省略可能） |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | array |
| 値の説明 | string の内容を delimiter で分割した文字列の配列を返します。 |

```
explode( delimiter, string, [limit] )
```

### ページ 10：12. 2. 文字列関数

■explode関数の例
Sample47.php
[図解] Sample47.php の実行結果として、区切り線（hr）を挟んで以下が表示される：
- limitナシ: `Array ( [0] => apple [1] => banana [2] => orange )`
- limitアリ (2): `Array ( [0] => apple [1] => banana,orange )`
- 区切り文字が無い (":"): `Array ( [0] => apple,banana,orange )`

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

### ページ 11：12. 2. 文字列関数

■implode関数
implode関数は、配列の各要素を指定の文字列で連結して、1つの文字列を返します。

・構文
implode( glue, piecies )

・引数
| 引数 | 説明 |
| --- | --- |
| glue | 連結文字列 |
| piecies | 連結したい文字列の配列 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | string |
| 値の説明 | 配列の要素を、glue文字列で連結した文字列を返します。 |

```
implode( glue, piecies )
```

### ページ 12：12. 2. 文字列関数

■implode関数の例
Sample48.php
[図解] Sample48.php の実行結果として、区切り線（hr）を挟んで「aaa-bbb-ccc」「aaabbbccc」が表示される。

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

