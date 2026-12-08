# LAMP講座 基礎 / 12-3. 数値関数

- **教科書**: LAMP講座 基礎
- **シラバス区分**: LAMP基礎
- **対応回次**: 第7回
- **ページ数**: 11 ページ
- **取得日時**: 2026-12-08T07:57:55.326Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/lamp-basics/12-03-numeric-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md)

## 📌 単元の概要

PHPの数値処理に関する基本関数（is_numeric, floor, round, max, min, rand）を学ぶ単元です。数値判定、小数の切り捨てや四捨五入・偶数丸め、配列や複数値からの最大値・最小値取得、指定範囲での乱数生成の構文と使い方をサンプルコードで確認します。

---

## 12-3. 数値関数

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

### ページ 2：12. 3. 数値関数

■is_numeric関数
is_numeric関数は、変数が数字または数値形式の文字列かを調べます。

・構文
is_numeric( var )

・引数
| 引数 | 説明 |
| --- | --- |
| var | 評価変数 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | bool |
| 値の説明 | 数値または数値形式の文字列である場合に TRUE、それ以外の場合に FALSE を返します。 |

```
is_numeric( var )
```

### ページ 3：12. 3. 数値関数

■is_numeric関数の例
Sample49.php
[図解] Sample49.php の実行結果として「$varは数値です」と表示される。

★$var の値を変えて試してみましょう。
【例1】
$var = "100";
【例2】
$var = "Hello";

```
<?php
$var = 100;

if (is_numeric($var)) {
    echo '$varは数値です';
} else {
    echo '$varは数値ではありません。';
}
?>
```

### ページ 4：12. 3. 数値関数

■floor関数
floor関数は、少数の端数を切り捨てた値を返します。

・構文
floor( value )

・引数
| 引数 | 説明 |
| --- | --- |
| value | 丸める値 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | float |
| 値の説明 | value をこえない最大の整数の値を返します。配列等を渡して、エラーが起きると FALSE を返します。 |

```
floor( value )
```

### ページ 5：12. 3. 数値関数

■round関数
round関数は、浮動小数点数を丸めた値を返します。

・構文
round( val, [ precision, [ mode ] ] )

・引数
| 引数 | 説明 |
| --- | --- |
| val | 丸める値 |
| precision | 丸める桁数。省略可能で、デフォルトは0 |
| mode | 丸めるモードを選択する。詳しくは公式レファレンス参照。省略可能 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | float |
| 値の説明 | precision で与えられた精度に丸められた値を返す。 |

```
round( val, [ precision, [ mode ] ] )
```

### ページ 6：12. 3. 数値関数

■floor関数とround関数の例
Sample50.php
[図解] Sample50.php の実行結果として、区切り線（hr）を挟んで「9」「10」「9.877」「9.876」が表示される。

```
<?php
// floorの例
$val = 9.8765;
echo floor($val);
echo "<hr>";

// roundの例1
echo round($val);
echo "<hr>";

// roundの例2
echo round($val, 3);
echo "<hr>";

// roundの例3(偶数丸め)
echo round($val, 3, PHP_ROUND_HALF_EVEN);
?>
```

### ページ 7：12. 3. 数値関数

■max関数
max関数は、複数の数値の中で最大の電値を返します。（複数の数値の中で最大の数値）

・構文
max( values )
max( value1, [ value2, [ value3, ... ] ])

・引数
| 引数 | 説明 |
| --- | --- |
| values | 値を含む配列 |
| value1 ... | 任意の比較可能な値 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | mixed |
| 値の説明 | 配列(values)だけ渡したときは、配列の中で最大の値を返す。複数の値(value1, value2 ...)の時は、それらの中で最大の値を返す |

```
max( values )
max( value1, [ value2, [ value3, ... ] ])
```

### ページ 8：12. 3. 数値関数

■min関数
min関数は、複数の数値の中で最小の数値を返します。

・構文
min( values )
min( value1, [ value2, [ value3, ... ] ])

・引数
| 引数 | 説明 |
| --- | --- |
| values | 値を含む配列 |
| value1 ... | 任意の比較可能な値 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | mixed |
| 値の説明 | 配列(values)だけ渡したときは、配列の中で最小の値を返す。複数の値(value1, value2 ...)の時は、それらの中で最小の値を返す |

```
min( values )
min( value1, [ value2, [ value3, ... ] ])
```

### ページ 9：12. 3. 数値関数

■max関数とmin関数の例
Sample51.php
[図解] Sample51.php の実行結果として、区切り線（hr）を挟んで「valuesの最大は90 最小は50」「abcの最大は300 最小は100」が表示される。

```
<?php
$values = [80, 50, 70, 90, 60];

echo "valuesの最大は".max($values);
echo " 最小は".min($values);
echo "<hr>";

$a = 100;
$b = 300;
$c = 200;

echo "abcの最大は".max($a, $b, $c);
echo " 最小は".min($a, $b, $c);
?>
```

### ページ 10：12. 3. 数値関数

■rand関数
rand関数は、乱数を生成して返します。

・構文
rand()
rand( min, max )

・引数
| 引数 | 説明 |
| --- | --- |
| min | 返す値の最小値（指定しない場合 0） |
| max | 返す値の最大値（指定しない場合 2147483647） |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | int |
| 値の説明 | min以上、max以下の整数値をランダムで返します。指定しない場合0 から 2147483647の間の乱数。※ 2147483647 は getrandmax() の値 |

```
rand()
rand( min, max )
```

### ページ 11：12. 3. 数値関数

■rand関数の例
Sample52.php
[図解] Sample52.php の実行結果例として、区切り線（hr）を挟んで「1043342506」「13」「はずれ」が表示される。

```
<?php
// 引数無し
echo rand();
echo "<hr>";

// 引数有り
echo rand(10, 15);
echo "<hr>";

// 例
$val = rand(1, 3);
switch ($val) {
    case 1:
        echo "大当たり";
        break;
    case 2:
        echo "当たり";
        break;
    case 3:
        echo "はずれ";
        break;
}
?>
```

