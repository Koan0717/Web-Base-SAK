# 📗 第8回：[LAMP基礎] PHP Programing 3 まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第8回 確認問題](../../quiz/by-lesson/lesson-08-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] データベースへの接続とSQLの実行
- [ ] CSVファイル入出力の実行
- [ ] XSS対策

## 📘 LAMP講座 基礎 / 12-7. MySQLi関数

> [📄 完全テキスト](../../text/lamp-basics/12-07-mysqli-functions.md) ｜ [📘 単元別ノート](../lamp-basics/12-07-mysqli-functions.md)

### 📌 単元要約

PHPからMySQLデータベースへ接続・操作するためのMySQLi関数群を学ぶ単元です。接続（mysqli_connect）・DB選択（mysqli_select_db）・文字コード設定（mysqli_set_charset）・切断（mysqli_close）の基本フローに加え、mysqli_query による INSERT / UPDATE / SELECT の実行、エラー取得（mysqli_error）、結果セットからの行取得（mysqli_fetch_assoc / mysqli_fetch_row）と行数取得（mysqli_num_rows）を習得します。

### 📝 要点サマリー

- 旧来の mysql_* 関数は PHP 5.5 以降で非推奨・廃止されており、mysqli_* 関数や PDO を使用する
- DB操作の基本フローは「mysqli_connect で接続 → mysqli_set_charset で文字コード設定 → mysqli_query でSQL実行 → mysqli_close で切断」
- mysqli_query() は SELECT 等では結果セット（mysqli_result）を返し、INSERT / UPDATE 等では成功時に TRUE、失敗時に FALSE を返す
- mysqli_error($con) で直近のMySQLエラー内容を取得でき、die()（または exit()）と組み合わせてエラー処理を行う
- fetch 操作は結果セットのカーソルを次の行へ進めて1行取り出し、次の行が無ければ Null を返す（whileループで全行取得）
- mysqli_fetch_assoc() はカラム名をキーとする連想配列、mysqli_fetch_row() は数値添字配列で1行を取得する
- mysqli_num_rows($res) で SELECT 等の結果セットの行数を整数で取得できる

### 💻 重要コマンド・コード例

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

### 📖 重要用語の解説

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

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 12-8. ファイルシステム関数

> [📄 完全テキスト](../../text/lamp-basics/12-08-filesystem-functions.md) ｜ [📘 単元別ノート](../lamp-basics/12-08-filesystem-functions.md)

### 📌 単元要約

PHPでテキストファイルやCSVファイルを読み書きするためのファイルシステム関数（fopen, fclose, fgets, fwrite, fgetcsv, fputcsv）を学ぶ単元です。fopen のオープンモード（r / w / a 等）の違い、1行ずつの読み込み・上書き/追記書き込み、CSVの配列変換に加え、日本語CSV読み込み時の「5C問題」と setlocale による対処法まで確認します。

### 📝 要点サマリー

- Linux環境でPHPからファイルを書き込むには、対象フォルダに書き込み権限（`chmod a+w` 等）が必要
- ファイル操作の基本フローは「fopen で開く → fgets / fwrite 等で読み書き → fclose で閉じる」
- fopen のモードは `r`（読み込み専用・ファイル無ければエラー）、`w`（上書き・中身リセット）、`a`（末尾追記・リセットなし）が基本
- fgets() はファイルから1行ずつ読み込み、終端に達すると FALSE を返すため while ループで全行処理できる
- fgetcsv() はCSVを1行読み込んで配列に分割し、fputcsv() は配列をCSV形式の1行として書き込む
- 日本語CSVの読み込みでは「5C問題」（特定の漢字が直後のカンマをエスケープしてしまう現象）が起きることがあり、setlocale() 等で対策する

### 💻 重要コマンド・コード例

**ページ2（12. 8. ファイルシステム関数）**

```
[root@localhost ~]# chmod a+w /var/www/html/sample
```

**ページ3（12. 8. ファイルシステム関数）**

```
fopen( filename, mode [, use_include_path ] )
```

**ページ5（12. 8. ファイルシステム関数）**

```
fclose( handle )
```

**ページ6（12. 8. ファイルシステム関数）**

```
fgets( handle [, length ] )
```

**ページ7（12. 8. ファイルシステム関数）**

```
<?php
// ファイルを開く(読み取りモード)
$file = fopen("file.txt", "r");

// ファイルの中身を1行ずつ読み取る
while ($line = fgets($file)) {
    echo $line."<br>\n";
}

// ファイルを閉じる
fclose($file);
?>
```

**ページ8（12. 8. ファイルシステム関数）**

```
fwrite( handle, string [, length ] )
```

**ページ9（12. 8. ファイルシステム関数）**

```
<?php
// ファイルを開く(書き込みモード)
$file = fopen("write.txt", "w");

// ファイルに書き込む
fwrite($file, "書き込みモード");

// ファイルを閉じる
fclose($file);
?>
```

**ページ9（12. 8. ファイルシステム関数）**

```
<?php
// ファイルを開く(追加書き込みモード)
$file = fopen("append.txt", "a");

// ファイルに書き込む
fwrite($file, "1行追加\n");

// ファイルを閉じる
fclose($file);
?>
```

**ページ10（12. 8. ファイルシステム関数）**

```
fgetcsv( handle [, length [, delimiter [, enclosure [, escape ] ] ] ])
```

**ページ11（12. 8. ファイルシステム関数）**

```
<?php
// ファイルを開く(読み取りモード)
$file = fopen("sample.csv", "r");

// CSVファイルの中身を1行ずつ読み取る
while ($data = fgetcsv($file)) {
    echo " No.:".$data[0];
    echo " 名前:".$data[1];
    echo " 年齢:".$data[2];
    echo " 住所:".$data[3];
    echo "<hr>";
}
// ファイルを閉じる
fclose($file);
?>
```

**ページ13（12. 8. ファイルシステム関数）**

```
<?php
// ロケールを設定。
setlocale(LC_ALL, 'ja_Jp.UTF-8');

// ファイルを開く(読み取りモード)
$file = fopen("nihongo.csv", "r");

// CSVファイルの中身を1行ずつ読み取る
while ($data = fgetcsv($file)) {
    echo " No.:".$data[0];
    echo " 名前:".$data[1];
    echo " 年齢:".$data[2];
    echo " 住所:".$data[3];
    echo "<hr>";
}

// ファイルを閉じる
fclose($file);
?>
```

**ページ14（12. 8. ファイルシステム関数）**

```
fputcsv( handle, fields [, delimiter [, enclosure [, escape_char ] ] ] )
```

**ページ15（12. 8. ファイルシステム関数）**

```
<?php
// ファイルを開く(書き込みモード)
$file = fopen("export.csv", "w");

// 元の配列(2次元)
$arr = [
    [1, "りんご", 100],
    [2, "バナナ", 150],
    [3, "みかん", 200]
];

// 配列を1つずつファイルに書き込む
foreach ($arr as $data) {
    fputcsv($file, $data);
}

// ファイルを閉じる
fclose($file);
?>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| fopen() | 指定したファイル名とモード（r, w, a など）でファイルを開き、ファイルポインタリソースを返す関数。 |
| fclose() | fopen() 等で開いたファイルを閉じる関数。 |
| fgets() | 開いたファイルから1行ずつ文字列を読み込む関数。終端に達すると FALSE を返す。 |
| fwrite() | 開いたファイルへ文字列を書き込む関数。書き込んだバイト数（失敗時は FALSE）を返す。 |
| fgetcsv() | CSVファイルから1行を読み込み、区切り文字（デフォルトはカンマ）で分割した配列を返す関数。 |
| fputcsv() | 配列をCSV形式にフォーマットしてファイルに1行書き込む関数。 |
| 5C問題 | 文字コード環境により「村」などの日本語文字が直後の文字をエスケープしてしまい、CSVの区切りがズレる問題。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 12-9. その他の関数

> [📄 完全テキスト](../../text/lamp-basics/12-09-other-functions.md) ｜ [📘 単元別ノート](../lamp-basics/12-09-other-functions.md)

### 📌 単元要約

Webアプリケーション開発で欠かせない重要な3つのPHP関数（isset, header, htmlspecialchars）を学ぶ単元です。フォーム送信の有無を判定する isset()、Locationヘッダで別ページへリダイレクトする header()、そしてユーザー入力のHTML特殊文字をエスケープしてXSS（クロスサイトスクリプティング）攻撃を防ぐ htmlspecialchars() の役割と実例を習得します。

### 📝 要点サマリー

- isset() は変数が存在し NULL 以外の値を持つかを判定し、GET/POSTパラメータの送信チェックによく使われる
- header() はHTTPレスポンスヘッダを送信する関数で、戻り値は無い（void）
- `header("Location: URL")` を使うことで、条件に応じて別ページへリダイレクトできる
- ユーザーからの入力値をそのまま echo すると、`<script>` タグ等が実行される XSS（クロスサイトスクリプティング）攻撃の危険がある
- htmlspecialchars() でHTML特殊文字をエスケープして単なる文字列に変換することで、XSS攻撃を回避できる

### 💻 重要コマンド・コード例

**ページ2（12. 9. その他の関数）**

```
isset( var [, ... ])
```

**ページ3（12. 9. その他の関数）**

```
<!DOCTYPE html>
<head>
    <meta charset="UTF-8">
    <title>サンプル</title>
</head>
<body>
    <form action="" method="GET">
        <input type="text" name="message"><br>
        <input type="submit">
    </form>

    <?php
    if (isset($_GET["message"])) {
        $message = $_GET["message"];
        echo "<hr>";
        echo "送信したメッセージは【{$message}】";
    }
    ?>

</body>
</html>
```

**ページ4（12. 9. その他の関数）**

```
header( header, [, replace [, http_response_code ] ])
```

**ページ5（12. 9. その他の関数）**

```
<!DOCTYPE html>
<head>
    <meta charset="UTF-8">
    <title>トップページ</title>
</head>
<body>
    <form action="Sample85.php" method="POST">
        1 + 1 = <input type="text" name="val"><br>
        <input type="submit">
    </form>
</body>
</html>
```

**ページ6（12. 9. その他の関数）**

```
<?php
if (isset($_POST["val"])) {
    if ($_POST["val"] == 2) {
        echo "正解です！";
    } else {
        // 不正解ならTOPページにリダイレクト
        header("Location: ./toppage.html");
    }
} else {
    // POST以外はTOPページにリダイレクト
    header("Location: ./toppage.html");
}
?>
```

**ページ7（12. 9. その他の関数）**

```
htmlspecialchars( string, [, flags [, encoding [, double_encode ] ] ])
```

**ページ8（12. 9. その他の関数）**

```
<!DOCTYPE html>
<head>
    <meta charset="UTF-8">
    <title>トップページ</title>
</head>
<body>
    <form action="Sample86.php" method="POST">
        <input type="text" name="message"><br>
        <input type="submit">
    </form>
</body>
</html>
```

**ページ8（12. 9. その他の関数）**

```
<?php
// XSS攻撃の対象となる
echo $_POST["message"];
?>
```

**ページ9（12. 9. その他の関数）**

```
<?php
// エスケープすることでXSS攻撃を回避
echo htmlspecialchars($_POST["message"]);
?>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| isset() | 変数が存在して NULL 以外の値が設定されているかを調べ、TRUE / FALSE を返す関数。 |
| header() | 生のHTTPレスポンスヘッダを送信する関数（戻り値は void）。リダイレクトなどに使う。 |
| Locationヘッダ | リダイレクト先のURLを指定するHTTPレスポンスヘッダ。`header("Location: ./toppage.html");` のように使う。 |
| htmlspecialchars() | HTMLの特殊文字（<, >, & など）をエスケープし、単なる文字列に変換してXSS攻撃を防ぐ関数。 |
| XSS攻撃（クロスサイトスクリプティング） | フォーム等から悪意のあるJavaScriptコードを入力・埋め込み、閲覧者のブラウザ上で任意のプログラムを実行させる攻撃。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
