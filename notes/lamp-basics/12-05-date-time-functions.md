# 📘 LAMP講座 基礎 / 12-5. 日付・時刻関数 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/12-05-date-time-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第7回まとめ](../by-lesson/lesson-07.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] substr関数の利用方法
- [ ] implode, explode関数の利用方法
- [ ] date関数の基本的な利用方法
- [ ] ユーザ定義関数の定義と実行

## 📌 単元要約

PHPの日付・時刻を扱う基本関数（date, mktime, time, strtotime）とUnixタイムスタンプの仕組みを学ぶ単元です。date() の多彩なフォーマット文字一覧、php.ini でのタイムゾーン設定（Asia/Tokyo）、mktime() を使った月末日・翌日の計算、strtotime() による英文形式からのタイムスタンプ変換を実例で習得します。

## 📝 要点サマリー

- Unixタイムスタンプは「1970年1月1日 0時0分0秒（UTC）からの経過秒数」を表す整数
- date(format, timestamp) はタイムスタンプを指定フォーマット（Y/m/d H:i:s など）の文字列に変換する
- php.ini で `date.timezone=Asia/Tokyo` を設定し Apache を再起動することで日本時間に合わせられる
- mktime(時, 分, 秒, 月, 日, 年) は指定日時のUnixタイムスタンプを返し、日に 0 を指定すると前月の最終日を取得できる
- time() は引数なしで現在のUnixタイムスタンプを返す
- strtotime() は "tomorrow" や "+5 day"、"last day of next month" などの英文形式の日付文字列をタイムスタンプに変換する

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| Unixタイムスタンプ | 1970年1月1日 0時0分0秒からの経過秒数を整数で表した日時表現。 |
| date() | 指定したUnixタイムスタンプ（省略時は現在時刻）を書式文字列に従って日付文字列にフォーマットする関数。 |
| date.timezone | php.ini でタイムゾーンを指定する設定項目。日本時間の場合は `Asia/Tokyo` を指定する。 |
| mktime() | 時・分・秒・月・日・年を指定してUnixタイムスタンプを取得する関数。 |
| time() | 現在のUnixタイムスタンプを int 型で返す関数。 |
| strtotime() | "now" や "+5 day" などの英文形式の日付文字列をUnixタイムスタンプに変換する関数。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
