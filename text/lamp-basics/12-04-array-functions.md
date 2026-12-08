# LAMP講座 基礎 / 12-4. 配列関数

- **教科書**: LAMP講座 基礎
- **シラバス区分**: LAMP基礎
- **対応回次**: 第7回
- **ページ数**: 10 ページ
- **取得日時**: 2026-12-08T07:58:42.713Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/lamp-basics/12-04-array-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md)

## 📌 単元の概要

PHPの配列を操作する代表的な関数（array_sum, array_search, count, sort, rsort, array_unique, shuffle）を学ぶ単元です。配列要素の合計計算、値によるキー検索、要素数カウント（再帰モード含む）、昇順・降順ソート、重複削除、シャッフルの構文と動作をサンプルコードで確認します。

---

## 12-4. 配列関数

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

### ページ 2：12. 4. 配列関数

■array_sum関数
array_sum関数は、配列の中の値の合計を計算して返します。

・構文
array_sum( array )

・引数
| 引数 | 説明 |
| --- | --- |
| array | 入力の配列 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | number |
| 値の説明 | 配列の中の値の合計を整数または float として返します。 |

Sample53.php
[図解] Sample53.php の実行結果として「15」が表示される。

```
array_sum( array )
```

```
<?php
$arr = [1, 2, 3, 4, 5];
echo array_sum($arr);
?>
```

### ページ 3：12. 4. 配列関数

■array_search関数
array_search関数は、指定した値を配列で検索し、見つかった場合に対応する最初のキーを返します。

・構文
array_search( needle, haystack, [ strict ] )

・引数
| 引数 | 説明 |
| --- | --- |
| needle | 検索したい値 |
| haystack | 配列 |
| strict | TRUE を指定すると、厳密な型比較を行います。 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | mixed |
| 値の説明 | needle が見つかった場合に配列のキー、それ以外の場合に FALSE を返します。 |

【補足】
似ている関数に、in_array関数があります。

```
array_search( needle, haystack, [ strict ] )
```

### ページ 4：12. 4. 配列関数

■array_search関数の例
Sample54.php
[図解] Sample54.php の実行結果として「日本のコードは jp です。」と表示される。

```
<?php
$arr = ["jp" => "日本", "us" => "アメリカ", "br" => "ブラジル"];

$code = array_search("日本", $arr);

if ($code != false) {
    echo "日本のコードは $code です。";
} else {
    echo "日本のコードが見つかりません。";
}
?>
```

### ページ 5：12. 4. 配列関数

■count関数
count関数は、配列の要素数を数えます。

・構文
count( array, [ mode ] )

・引数
| 引数 | 説明 |
| --- | --- |
| array | 配列 |
| mode | 1（COUNT_RECURSIVE）を指定すると、再帰的にカウントします。 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | int |
| 値の説明 | 配列の要素数を返します。 |

```
count( array, [ mode ] )
```

### ページ 6：12. 4. 配列関数

■sort関数
sort関数は、配列の中身をソートします。

・構文
sort( array, [ sort_flags ] )

・引数
| 引数 | 説明 |
| --- | --- |
| array | 配列 |
| sort_flags | ソートの動作を変更するオプション。省略可能。 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | bool |
| 値の説明 | 成功した場合にTRUE、失敗の場合にFALSEを返します。 |

【補足】
逆順でのソートは、rsort関数を使います。

```
sort( array, [ sort_flags ] )
```

### ページ 7：12. 4. 配列関数

■count関数とsort関数の例
Sample55.php
[図解] Sample55.php の実行結果として、区切り線（hr）を挟んで「3」（通常モード）と「6」（再帰モード COUNT_RECURSIVE）が表示される。

Sample56.php
[図解] Sample56.php の実行結果として、区切り線（hr）を挟んで以下が表示される：
- 昇順（sort）: `Array ( [0] => 10 [1] => 20 [2] => 30 [3] => 40 [4] => 50 )`
- 降順（rsort）: `Array ( [0] => 50 [1] => 40 [2] => 30 [3] => 20 [4] => 10 )`

```
<?php
$arr = [ 10, "hello", [1, 2, 3]];
// 通常モード
echo count($arr);
echo "<hr>";

// 再帰モード
echo count($arr, COUNT_RECURSIVE);
?>
```

```
<?php
$arr = [40, 10, 30, 20, 50];
// 昇順でソート
sort($arr);
print_r($arr);
echo "<hr>";

// 降順でソート
rsort($arr);
print_r($arr);
?>
```

### ページ 8：12. 4. 配列関数

■array_unique関数
array_unique関数は、配列から重複を削除して、新規の配列を返します。

・構文
array_unique( array, [ sort_flags ] )

・引数
| 引数 | 説明 |
| --- | --- |
| array | 配列 |
| sort_flags | 同一の値の比較方法を変更します。省略可能 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | array |
| 値の説明 | 値に重複の無い新規の配列を返します。sort_flags に基づいて値を比較し、等しかった場合には初めの要素のキーと値が保持されます。 |

```
array_unique( array, [ sort_flags ] )
```

### ページ 9：12. 4. 配列関数

■shuffle関数
shuffle関数は、配列をシャッフルする関数です。

・構文
shuffle( array )

・引数
| 引数 | 説明 |
| --- | --- |
| array | 配列 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | bool |
| 値の説明 | 成功した場合にTRUE、失敗の場合にFALSEを返します。 |

```
shuffle( array )
```

### ページ 10：12. 4. 配列関数

■array_unique関数とshuffle関数の例
Sample57.php
[図解] Sample57.php の実行結果として `Array ( [0] => apple [1] => banana [3] => orange )` が表示される（重複要素が削除され、初めのキーが保持される）。

Sample58.php
[図解] Sample58.php の実行結果例として `Array ( [0] => 2 [1] => 4 [2] => 1 [3] => 5 [4] => 3 )` が表示される。

```
<?php
$arr = ["apple", "banana", "apple",
"orange", "banana"];

$arr = array_unique($arr);
print_r($arr);
?>
```

```
<?php
$arr = [1,2,3,4,5];
shuffle($arr);
print_r($arr);
?>
```

