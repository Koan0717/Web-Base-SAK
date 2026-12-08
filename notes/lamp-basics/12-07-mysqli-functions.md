# 📘 LAMP講座 基礎 / 12-7. MySQLi関数 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/12-07-mysqli-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第8回まとめ](../by-lesson/lesson-08.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] データベースへの接続とSQLの実行
- [ ] CSVファイル入出力の実行
- [ ] XSS対策

## 📌 単元要約

PHPからMySQLデータベースへ接続・操作するためのMySQLi関数群を学ぶ単元です。接続（mysqli_connect）・DB選択（mysqli_select_db）・文字コード設定（mysqli_set_charset）・切断（mysqli_close）の基本フローに加え、mysqli_query による INSERT / UPDATE / SELECT の実行、エラー取得（mysqli_error）、結果セットからの行取得（mysqli_fetch_assoc / mysqli_fetch_row）と行数取得（mysqli_num_rows）を習得します。

## 📝 要点サマリー

- 旧来の mysql_* 関数は PHP 5.5 以降で非推奨・廃止されており、mysqli_* 関数や PDO を使用する
- DB操作の基本フローは「mysqli_connect で接続 → mysqli_set_charset で文字コード設定 → mysqli_query でSQL実行 → mysqli_close で切断」
- mysqli_query() は SELECT 等では結果セット（mysqli_result）を返し、INSERT / UPDATE 等では成功時に TRUE、失敗時に FALSE を返す
- mysqli_error($con) で直近のMySQLエラー内容を取得でき、die()（または exit()）と組み合わせてエラー処理を行う
- fetch 操作は結果セットのカーソルを次の行へ進めて1行取り出し、次の行が無ければ Null を返す（whileループで全行取得）
- mysqli_fetch_assoc() はカラム名をキーとする連想配列、mysqli_fetch_row() は数値添字配列で1行を取得する
- mysqli_num_rows($res) で SELECT 等の結果セットの行数を整数で取得できる

## 💻 重要コマンド・コード例

**ページ2（12. 7. MYSQLi関数）**

```
create database sample_db default character set utf8mb4 collate utf8mb4_unicode_ci;
```

**ページ2（12. 7. MYSQLi関数）**

```
create table members(
id int primary key auto_increment,
name varchar(50) not null default '-',
age int not null default 0,
address varchar(50) not null default '-'
) default charset=utf8mb4 collate=utf8mb4_unicode_ci;
```

**ページ3（12. 7. MYSQLi関数）**

```
mysqli_connect( host, username, passwd, dbname, port, socket)
```

**ページ4（12. 7. MYSQLi関数）**

```
mysqli_close( link )
```

**ページ5（12. 7. MYSQLi関数）**

```
<?php
$con = mysqli_connect("localhost", "username", "password", "sample_db");

if (!$con) {
    die("接続できませんでした");
}

echo "接続に成功しました";
mysqli_close($con);
?>
```

**ページ6（12. 7. MYSQLi関数）**

```
mysqli_select_db( link, dbname )
```

**ページ7（12. 7. MYSQLi関数）**

```
<?php
$con = mysqli_connect("localhost", "username", "password");
if (!$con) {
    die("接続できませんでした");
}

$res = mysqli_select_db($con, "sample_db");
if (!$res) {
    die("sample_dbを使用できません");
}
echo "sample_dbを選択しました";

mysqli_close($con);
?>
```

**ページ8（12. 7. MYSQLi関数）**

```
mysqli_set_charset ( link, charset )
```

**ページ9（12. 7. MYSQLi関数）**

```
<?php
$con = mysqli_connect("localhost", "username", "password", "sample_db");
if (!$con) {
    die("接続できませんでした");
}
echo "接続に成功しました<br>\n";

$charset = "utf8";
$res = mysqli_set_charset($con, $charset);
if (!$res) {
    die($charset."の読み込みに失敗しました");
}
echo "文字コードを【 $charset 】に変更しました<br>\n";

mysqli_close($con);
?>
```

**ページ10（12. 7. MYSQLi関数）**

```
mysqli_query( link, query )
```

**ページ11（12. 7. MYSQLi関数）**

```
mysqli_error ( link )
```

**ページ12（12. 7. MYSQLi関数）**

```
<?php
$con = mysqli_connect("localhost", "username", "password", "sample_db");
if (!$con) {
    die("接続できませんでした");
}
mysqli_set_charset($con, "utf8");

// sqlの発行
$sql = "insert into members (name, age, address) values ('田中', 25, '東京都')";
$res = mysqli_query($con, $sql);
if (!$res) {
    die(mysqli_error($con));
}
echo "レコードを挿入しました";

// 接続終了
mysqli_close($con);
?>
```

**ページ13（12. 7. MYSQLi関数）**

```
<?php
$con = mysqli_connect("localhost", "username", "password", "sample_db");
if (!$con) {
    die("接続できませんでした");
}
mysqli_set_charset($con, "utf8");

// sqlの発行
$sql = "update members set age = 26 where id = 1";
$res = mysqli_query($con, $sql);
if (!$res) {
    die(mysqli_error($con));
}
echo "レコードを更新しました";

// 接続終了
mysqli_close($con);
?>
```

**ページ14（12. 7. MYSQLi関数）**

```
<?php
$con = mysqli_connect("localhost", "username", "password", "sample_db");
if (!$con) {
    die("接続できませんでした");
}
mysqli_set_charset($con, "utf8");

// sqlの発行
$sql = "select * from members";
$res = mysqli_query($con, $sql);
while ($row = mysqli_fetch_assoc($res)) {
    print_r($row);
    echo "<br>\n";
}

// 接続終了
mysqli_close($con);
?>
```

**ページ16（12. 7. MYSQLi関数）**

```
mysqli_fetch_assoc( result )
```

**ページ17（12. 7. MYSQLi関数）**

```
<?php
$con = mysqli_connect("localhost", "root", "", "sample_db");
if (!$con) {
    die("接続できませんでした");
}
mysqli_set_charset($con, "utf8");

// sqlの発行
$sql = "select * from members";
$res = mysqli_query($con, $sql);

echo "<table border = 1>";
echo "<tr>";
echo "<th>id</th>";
echo "<th>name</th>";
echo "<th>age</th>";
echo "<th>address</th>";
echo "</tr>";
```

**ページ18（12. 7. MYSQLi関数）**

```
while ($row = mysqli_fetch_assoc($res)) {
    echo "<tr>";
    echo "<td>".$row["id"]."</td>";
    echo "<td>".$row["name"]."</td>";
    echo "<td>".$row["age"]."</td>";
    echo "<td>".$row["address"]."</td>";
    echo "</tr>";
}
echo "</table>";

// 接続終了
mysqli_close($con);
?>
```

**ページ19（12. 7. MYSQLi関数）**

```
mysqli_fetch_row( result )
```

**ページ20（12. 7. MYSQLi関数）**

```
<?php
$con = mysqli_connect("localhost", "username", "password", "sample_db");
if (!$con) {
    die("接続できませんでした");
}
mysqli_set_charset($con, "utf8");

// sqlの発行
$sql = "select * from members";
$res = mysqli_query($con, $sql);
while ($row = mysqli_fetch_row($res)) {
    print_r($row);
    echo "<br>\n";
}

// 接続終了
mysqli_close($con);
?>
```

**ページ21（12. 7. MYSQLi関数）**

```
mysqli_num_rows( result )
```

**ページ22（12. 7. MYSQLi関数）**

```
<?php
$con = mysqli_connect("localhost", "username", "password", "sample_db");
if (!$con) {
    die("接続できませんでした");
}
mysqli_set_charset($con, "utf8");

// sqlの発行
$sql = "select * from members";
$res = mysqli_query($con, $sql);
$num = mysqli_num_rows($res);

echo "行数 : ".$num;

// 接続終了
mysqli_close($con);
?>
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| mysqli_connect() | ホスト名・ユーザー名・パスワード・DB名を指定してMySQLサーバへ接続し、接続リソースを返す関数。 |
| mysqli_close() | オープンしているMySQLデータベース接続を閉じる関数。 |
| mysqli_select_db() | 接続後に使用するデータベースを選択・変更する関数。 |
| mysqli_set_charset() | 現在のDB接続におけるデフォルトの文字セット（例: utf8）を設定する関数。 |
| mysqli_query() | MySQL上でSQL文を実行する関数。SELECT等では結果セット、それ以外は TRUE / FALSE を返す。 |
| mysqli_error() | 直近のMySQL操作で発生したエラー内容を文字列で返す関数。 |
| mysqli_fetch_assoc() | 結果セットから次の1行をカラム名がキーの連想配列として取得する関数。行が無ければ Null を返す。 |
| mysqli_fetch_row() | 結果セットから次の1行を数値添字の配列として取得する関数。 |
| mysqli_num_rows() | SELECT等の結果セットに含まれる行数を int 型で返す関数。 |
| die() / exit() | 引数のメッセージを表示してPHPスクリプトの実行を終了する関数。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
