# 📗 第7回：[LAMP基礎] PHP Programing 2 まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第7回 確認問題](../../quiz/by-lesson/lesson-07-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] substr関数の利用方法
- [ ] implode, explode関数の利用方法
- [ ] date関数の基本的な利用方法
- [ ] ユーザ定義関数の定義と実行

## 📘 LAMP講座 基礎 / 12-1. 関数とは

> [📄 完全テキスト](../../text/lamp-basics/12-01-what-are-functions.md) ｜ [📘 単元別ノート](../lamp-basics/12-01-what-are-functions.md)

### 📌 単元要約

プログラミングにおける「関数」の基本概念（引数・処理・戻り値）を学ぶ単元です。strlen関数とprint関数を例に、引数によって戻り値が変わる関数と、中間の処理（出力）のみが変わって戻り値は常に一定（1）の関数の違いを確認します。また、PHP公式ドキュメントにおける関数の構文・定義式の読み方（引数の型と戻り値の型）も習得します。

### 📝 要点サマリー

- 関数は「与えられた条件（引数）に基づいて処理を行い、結果（戻り値）を返す」仕組み
- 引数は関数に与える条件であり、引数が無い関数も存在する
- 戻り値は実行結果として呼び出し元に返される値であり、戻り値が無い場合（void）もある
- strlen関数は引数の文字列の長さ（バイト数/文字数）を戻り値として返す
- print関数は引数の文字列を出力するが、戻り値は引数に関係なく常に整数 1 を返す
- 公式ドキュメントの定義式 `print ( string $arg ) : int` は「string型の引数を受け取り、int型の戻り値を返す」ことを示す

### 💻 重要コマンド・コード例

**ページ3（12. 1. 関数とは）**

```
<?php
// 引数は「Hello」
// 戻り値を $len に代入
$len = strlen("Hello");

// $len の値をデバッグ表示
var_dump($len);
?>
```

**ページ4（12. 1. 関数とは）**

```
<?php
// 引数は「Hello」
// 戻り値を $a に代入
$a = print("Hello");
echo "<hr>";
// $a の値をデバッグ表示
var_dump($a);
?>
```

**ページ5（12. 1. 関数とは）**

```
print ( string $arg ) : int
```

**ページ6（12. 1. 関数とは）**

```
print ( args )
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 関数 | 与えられた条件（引数）に基づいて何らかの処理を行い、結果（戻り値）を返す仕組み。 |
| 引数（ひきすう） | 関数に与える条件やデータのこと。値によって処理や結果が変わる（引数が無いこともある）。 |
| 戻り値 | 関数を実行した結果、呼び出し元に返される値のこと。戻り値が無い場合（void）もある。 |
| void | 関数に戻り値が無いことを表す型表記。 |
| strlen() | 引数に指定した文字列の長さを返すPHPの関数。 |
| print() | 文字列を出力する関数。戻り値として常に int型の 1 を返す。 |
| var_dump() | 変数の型と値をデバッグ表示するPHPの関数。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 12-2. 文字列関数

> [📄 完全テキスト](../../text/lamp-basics/12-02-string-functions.md) ｜ [📘 単元別ノート](../lamp-basics/12-02-string-functions.md)

### 📌 単元要約

PHPで頻繁に使われる基本的な文字列操作関数（strlen, strstr, substr, str_replace, explode, implode）の構文・引数・戻り値と実例を学ぶ単元です。長さの取得、検索、部分切り出し、置換、区切り文字での配列分割、配列要素の文字列連結まで一通り扱います。マルチバイト文字を扱う場合の `mb_*` 関数についても補足されています。

### 📝 要点サマリー

- strlen() は文字列の長さをバイト数で返す（文字数で調べる場合は mb_strlen() を使用）
- strstr() は指定文字列が最初に現れる位置以降の文字列を返し、見つからない場合は false を返す
- substr() は開始位置（0始まり、負の値で末尾から）と長さで文字列の一部を切り出す
- str_replace() は検索文字列を置換文字列に置き換え、第4引数に置換回数を格納でき、配列にも使える
- explode() は区切り文字列で文字列を分割して配列を返し、limit で要素数の上限を指定できる
- implode() は配列の各要素を指定の連結文字列でつないで1つの文字列にする

### 💻 重要コマンド・コード例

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

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| strlen() | 文字列の長さをバイト数で返す関数。文字数で数える場合は mb_strlen() を使用する。 |
| mb_strlen() | マルチバイト文字列（日本語など）の文字数を調べる関数。 |
| strstr() | 文字列の中で指定文字列が最初に現れる位置以降を返す関数。見つからない場合は false。 |
| substr() | 文字列の開始位置（0始まり）と長さから一部を切り出して返す関数。マルチバイト対応は mb_substr()。 |
| str_replace() | 対象文字列（または配列）内の検索文字列を指定の文字列に置換する関数。 |
| explode() | 文字列を指定の区切り文字列（delimiter）で分割し、配列として返す関数。 |
| implode() | 配列の各要素を指定の連結文字列（glue）で連結し、1つの文字列として返す関数。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 12-3. 数値関数

> [📄 完全テキスト](../../text/lamp-basics/12-03-numeric-functions.md) ｜ [📘 単元別ノート](../lamp-basics/12-03-numeric-functions.md)

### 📌 単元要約

PHPの数値処理に関する基本関数（is_numeric, floor, round, max, min, rand）を学ぶ単元です。数値判定、小数の切り捨てや四捨五入・偶数丸め、配列や複数値からの最大値・最小値取得、指定範囲での乱数生成の構文と使い方をサンプルコードで確認します。

### 📝 要点サマリー

- is_numeric() は変数が数値または数値形式の文字列（例: "100"）であるかを判定し bool を返す
- floor() は小数の端数を切り捨て、元の値を超えない最大の整数を float 型で返す
- round() は浮動小数点数を指定桁数（デフォルト0）で丸め、第3引数で偶数丸め（PHP_ROUND_HALF_EVEN）などのモードを指定できる
- max()・min() は配列または複数の引数の中から最大値・最小値を返す
- rand(min, max) は min 以上 max 以下のランダムな整数を返す（引数省略時は 0 〜 getrandmax()）

### 💻 重要コマンド・コード例

**ページ2（12. 3. 数値関数）**

```
is_numeric( var )
```

**ページ3（12. 3. 数値関数）**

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

**ページ4（12. 3. 数値関数）**

```
floor( value )
```

**ページ5（12. 3. 数値関数）**

```
round( val, [ precision, [ mode ] ] )
```

**ページ6（12. 3. 数値関数）**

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

**ページ7（12. 3. 数値関数）**

```
max( values )
max( value1, [ value2, [ value3, ... ] ])
```

**ページ8（12. 3. 数値関数）**

```
min( values )
min( value1, [ value2, [ value3, ... ] ])
```

**ページ9（12. 3. 数値関数）**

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

**ページ10（12. 3. 数値関数）**

```
rand()
rand( min, max )
```

**ページ11（12. 3. 数値関数）**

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

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| is_numeric() | 変数が数値または数値形式の文字列かどうかを判定し、TRUE / FALSE を返す関数。 |
| floor() | 小数の端数を切り捨て、引数以下の最大の整数を float 型で返す関数。 |
| round() | 浮動小数点数を指定の桁数・丸めモードで丸めた値を返す関数。 |
| PHP_ROUND_HALF_EVEN | round() の第3引数に指定する定数で、端数がちょうど0.5のときに最も近い偶数へ丸める（偶数丸め）。 |
| max() | 配列または複数の引数の中から最大の値を返す関数。 |
| min() | 配列または複数の引数の中から最小の値を返す関数。 |
| rand() | 指定した最小値（min）以上、最大値（max）以下の整数乱数を生成する関数。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 12-4. 配列関数

> [📄 完全テキスト](../../text/lamp-basics/12-04-array-functions.md) ｜ [📘 単元別ノート](../lamp-basics/12-04-array-functions.md)

### 📌 単元要約

PHPの配列を操作する代表的な関数（array_sum, array_search, count, sort, rsort, array_unique, shuffle）を学ぶ単元です。配列要素の合計計算、値によるキー検索、要素数カウント（再帰モード含む）、昇順・降順ソート、重複削除、シャッフルの構文と動作をサンプルコードで確認します。

### 📝 要点サマリー

- array_sum() は配列内の数値の合計を int または float で返す
- array_search() は配列から指定した値を検索し、最初に見つかったキーを返す（見つからない場合は FALSE）
- count() は配列の要素数を返し、第2引数に COUNT_RECURSIVE を指定すると多次元配列も再帰的にカウントする
- sort() は配列を昇順に、rsort() は降順に並び替える（元の配列を直接変更し bool を返す）
- array_unique() は配列から重複する値を削除した新しい配列を返し、初めの要素のキーを保持する
- shuffle() は配列の要素をランダムに並び替える（元の配列を直接変更し bool を返す）

### 💻 重要コマンド・コード例

**ページ2（12. 4. 配列関数）**

```
array_sum( array )
```

**ページ2（12. 4. 配列関数）**

```
<?php
$arr = [1, 2, 3, 4, 5];
echo array_sum($arr);
?>
```

**ページ3（12. 4. 配列関数）**

```
array_search( needle, haystack, [ strict ] )
```

**ページ4（12. 4. 配列関数）**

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

**ページ5（12. 4. 配列関数）**

```
count( array, [ mode ] )
```

**ページ6（12. 4. 配列関数）**

```
sort( array, [ sort_flags ] )
```

**ページ7（12. 4. 配列関数）**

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

**ページ7（12. 4. 配列関数）**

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

**ページ8（12. 4. 配列関数）**

```
array_unique( array, [ sort_flags ] )
```

**ページ9（12. 4. 配列関数）**

```
shuffle( array )
```

**ページ10（12. 4. 配列関数）**

```
<?php
$arr = ["apple", "banana", "apple",
"orange", "banana"];

$arr = array_unique($arr);
print_r($arr);
?>
```

**ページ10（12. 4. 配列関数）**

```
<?php
$arr = [1,2,3,4,5];
shuffle($arr);
print_r($arr);
?>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| array_sum() | 配列の中の値の合計を計算して返す関数。 |
| array_search() | 指定した値を配列から検索し、見つかった場合は対応する最初のキー、見つからない場合は FALSE を返す関数。 |
| count() | 配列の要素数を数える関数。COUNT_RECURSIVE を指定すると再帰的にカウントする。 |
| sort() | 配列の中身を昇順にソートする関数。成功時 TRUE、失敗時 FALSE を返す。 |
| rsort() | 配列の中身を降順（逆順）にソートする関数。 |
| array_unique() | 配列から重複する値を削除して、新規の配列を返す関数。初めの要素のキーが保持される。 |
| shuffle() | 配列の要素の順序をランダムにシャッフルする関数。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 12-5. 日付・時刻関数

> [📄 完全テキスト](../../text/lamp-basics/12-05-date-time-functions.md) ｜ [📘 単元別ノート](../lamp-basics/12-05-date-time-functions.md)

### 📌 単元要約

PHPの日付・時刻を扱う基本関数（date, mktime, time, strtotime）とUnixタイムスタンプの仕組みを学ぶ単元です。date() の多彩なフォーマット文字一覧、php.ini でのタイムゾーン設定（Asia/Tokyo）、mktime() を使った月末日・翌日の計算、strtotime() による英文形式からのタイムスタンプ変換を実例で習得します。

### 📝 要点サマリー

- Unixタイムスタンプは「1970年1月1日 0時0分0秒（UTC）からの経過秒数」を表す整数
- date(format, timestamp) はタイムスタンプを指定フォーマット（Y/m/d H:i:s など）の文字列に変換する
- php.ini で `date.timezone=Asia/Tokyo` を設定し Apache を再起動することで日本時間に合わせられる
- mktime(時, 分, 秒, 月, 日, 年) は指定日時のUnixタイムスタンプを返し、日に 0 を指定すると前月の最終日を取得できる
- time() は引数なしで現在のUnixタイムスタンプを返す
- strtotime() は "tomorrow" や "+5 day"、"last day of next month" などの英文形式の日付文字列をタイムスタンプに変換する

### 💻 重要コマンド・コード例

**ページ2（12. 5. 日付・時刻関数）**

```
date( format [, timestamp ] )
```

**ページ7（12. 5. 日付・時刻関数）**

```
<?php
//「2020年1月1日 1時23分45秒」の形式
$date1 = date("Y年n月j日 G時i分s秒");

//「2020/01/01 01:23:45」の形式
$date2 = date("Y/m/d H:i:s");

//「01:23:45 AM」の形式
$date3 = date("h:i:s A");

// 今日の曜日(Sunday〜Saturday)
$date4 = date("l");

// 表示
echo $date1;
echo "<hr>";
echo $date2;
echo "<hr>";
echo $date3;
echo "<hr>";
echo $date4;
?>
```

**ページ8（12. 5. 日付・時刻関数）**

```
<?php
$date = date("l \\t\h\\e jS");
echo $date;
?>
```

**ページ8（12. 5. 日付・時刻関数）**

```
date.timezone=Asia/Tokyo
```

**ページ9（12. 5. 日付・時刻関数）**

```
mktime ([ hour [, minute [, second [, month [, day [, year [, is_dst ] ] ] ] ] ] ])
```

**ページ10（12. 5. 日付・時刻関数）**

```
<?php
// 1970年1月1日 10時0分0秒
$ts1 = mktime(10, 0, 0, 1, 1, 1970);
echo $ts1;
echo "<hr>";

// 以下は同じ
$ts2 = mktime(0, 0, 0, 2, 29, 2020);
$ts3 = mktime(0, 0, 0, 3, 0, 2020);
$ts4 = mktime(-24, 0, 0, 3, 1, 2020);
echo $ts2."<br>\n";
echo $ts3."<br>\n";
echo $ts4;
?>
```

**ページ11（12. 5. 日付・時刻関数）**

```
<?php
// 2020年4月1日
$ts1 = mktime(0, 0, 0, 4, 1, 2020);
echo date("Y年m月d日", $ts1);
echo "<hr>";

// 明日の日付
$ts2 = mktime(0, 0, 0, date("m"), date("d") + 1, date("Y"));
echo date("Y年m月d日", $ts2);
echo "<hr>";

// 今月の1日
$ts3 = mktime(0, 0, 0, date("m"), 1, date("Y"));
echo date("Y年m月d日", $ts3);
echo "<hr>";

// 今月の最終日
$ts4 = mktime(0, 0, 0, date("m") + 1, 0, date("Y"));
echo date("Y年m月d日", $ts4);
?>
```

**ページ12（12. 5. 日付・時刻関数）**

```
time( )
```

**ページ12（12. 5. 日付・時刻関数）**

```
<?php
$tomorrow = time() + (24 * 60 * 60);
echo date("Y-m-d", $tomorrow);
?>
```

**ページ13（12. 5. 日付・時刻関数）**

```
strtotime( time [, now ])
```

**ページ14（12. 5. 日付・時刻関数）**

```
<?php
$now = strtotime("now");
$tomorrow = strtotime("tomorrow");
$lastday = strtotime("last day of next month");
$aprilfool = strtotime("2020/4/1");
$sunday = strtotime("next sunday");
$plus5day = strtotime("+5 day");

echo date("Y/m/d", $now);
echo "<hr>";
echo date("Y/m/d", $tomorrow);
echo "<hr>";
echo date("Y/m/d", $lastday);
echo "<hr>";
echo date("Y/m/d", $aprilfool);
echo "<hr>";
echo date("Y/m/d", $sunday);
echo "<hr>";
echo date("Y/m/d", $plus5day);
?>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| Unixタイムスタンプ | 1970年1月1日 0時0分0秒からの経過秒数を整数で表した日時表現。 |
| date() | 指定したUnixタイムスタンプ（省略時は現在時刻）を書式文字列に従って日付文字列にフォーマットする関数。 |
| date.timezone | php.ini でタイムゾーンを指定する設定項目。日本時間の場合は `Asia/Tokyo` を指定する。 |
| mktime() | 時・分・秒・月・日・年を指定してUnixタイムスタンプを取得する関数。 |
| time() | 現在のUnixタイムスタンプを int 型で返す関数。 |
| strtotime() | "now" や "+5 day" などの英文形式の日付文字列をUnixタイムスタンプに変換する関数。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 12-6. ユーザー定義関数

> [📄 完全テキスト](../../text/lamp-basics/12-06-user-defined-functions.md) ｜ [📘 単元別ノート](../lamp-basics/12-06-user-defined-functions.md)

### 📌 単元要約

PHPで独自の関数を作成する「ユーザー定義関数」の構文と使い方を学ぶ単元です。`function` キーワードによる定義方法、引数なし・あり・戻り値あり（`return` 文）の実装例、さらにPHPにおける「変数の有効範囲（スコープ）」のルール（関数の内外で変数は独立していること）を確認します。

### 📝 要点サマリー

- ユーザー定義関数は `function 関数名($引数1, ...) { 処理; return 戻り値; }` で定義する
- 戻り値を返さない場合は `return` 文を省略するか、戻り値のみを省略できる
- 関数内で作成した変数は、その関数の外側や別の関数の中からアクセスできない（ローカルスコープ）
- 関数の外で作成した変数も、原則として関数の中からはそのままアクセスできない

### 💻 重要コマンド・コード例

**ページ2（12. 6. ユーザー定義関数）**

```
function 関数名() {
    実装したい処理
    return 戻り値;
}
```

**ページ2（12. 6. ユーザー定義関数）**

```
function 関数名( $引数1, ... ) {
    実装したい処理
    return 戻り値;
}
```

**ページ3（12. 6. ユーザー定義関数）**

```
<?php
// 関数の定義(引数、戻り値なし)
function message()
{
    echo "Hello World";
    echo "<hr>";
}

// 関数の呼び出し
message();
?>
```

**ページ3（12. 6. ユーザー定義関数）**

```
<?php
// 関数の定義(引数1つ、戻り値なし)
function message($a){
    echo "引数は".$a."です。";
}

// 関数の呼び出し
message(100);
?>
```

**ページ4（12. 6. ユーザー定義関数）**

```
<?php
// 関数の定義(引数2つ、戻り値あり)
function calc($x, $y)
{
    return $x + $y;
}

// 関数の呼び出し
$sum = calc(100, 200);
echo $sum;
?>
```

**ページ5（12. 6. ユーザー定義関数）**

```
<?php
$test = "てすと";

function sample1(){
    $test1 = "テスト1";
    echo $test1;      // ← これはOK
    echo $test;       // ← これはNG
}

function sample2(){
    echo $test1;      // ← これはNG
}

echo $test;           // ← これはOK
echo $test1;          // ← これはNG
sample1();
sample2();
?>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| ユーザー定義関数 | PHPに標準で用意されている関数とは別に、開発者が独自に定義して再利用できる関数。 |
| function | ユーザー定義関数を宣言するためのPHPキーワード。 |
| return | 関数の処理を終了し、呼び出し元へ戻り値を返すための文。 |
| 変数のスコープ（有効範囲） | 変数が参照・アクセスできる範囲のこと。PHPでは関数の内側と外側でスコープが分離されている。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
