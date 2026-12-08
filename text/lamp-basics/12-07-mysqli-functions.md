# LAMP講座 基礎 / 12-7. MySQLi関数

- **教科書**: LAMP講座 基礎
- **シラバス区分**: LAMP基礎
- **対応回次**: 第8回
- **ページ数**: 22 ページ
- **取得日時**: 2026-12-08T08:01:43.144Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/lamp-basics/12-07-mysqli-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md)

## 📌 単元の概要

PHPからMySQLデータベースへ接続・操作するためのMySQLi関数群を学ぶ単元です。接続（mysqli_connect）・DB選択（mysqli_select_db）・文字コード設定（mysqli_set_charset）・切断（mysqli_close）の基本フローに加え、mysqli_query による INSERT / UPDATE / SELECT の実行、エラー取得（mysqli_error）、結果セットからの行取得（mysqli_fetch_assoc / mysqli_fetch_row）と行数取得（mysqli_num_rows）を習得します。

---

## 12-7. MySQLi関数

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

### ページ 2：12. 7. MYSQLi関数

■概要
ここではmysqli関数を使って、PHPからデータベースへの接続・操作方法を学びます。
以前はこれとよく似たmysql関数が使用されていましたが、PHP5.5以降は非推奨・廃止となっているので注意してください。

※なお、この他にもデータベースへの接続方法としてはPDO方式などがあります。

▼準備（※以下の青字の箇所は、文字コード設定済みなら不要です。）
このセクションで使うデータベースを一つ用意しましょう。
テキストでは、「sample_db」を作成して使用していきます。

さらに以下のテーブルを作成しましょう。

```
create database sample_db default character set utf8mb4 collate utf8mb4_unicode_ci;
```

```
create table members(
id int primary key auto_increment,
name varchar(50) not null default '-',
age int not null default 0,
address varchar(50) not null default '-'
) default charset=utf8mb4 collate=utf8mb4_unicode_ci;
```

### ページ 3：12. 7. MYSQLi関数

■mysqli_connect関数
mysqli_connect 関数は、MySQL サーバへの接続をオープンする際に使用されます。

・構文
mysqli_connect( host, username, passwd, dbname, port, socket)

・引数
| 引数 | 説明 |
| --- | --- |
| host | データベースのホスト名 |
| username | 接続するユーザー名 |
| passwd | パスワード |
| dbname | 接続するデータベース名 |
| port | 接続するサーバのポート番号 |
| socket | 使用するソケット |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | mysqli |
| 値の説明 | MySQLへの接続リソース。失敗した場合、「FALSE」。 |

```
mysqli_connect( host, username, passwd, dbname, port, socket)
```

### ページ 4：12. 7. MYSQLi関数

■mysqli_close関数
mysqli_close関数は、事前にオープンしているデータベース接続を閉じる関数です。

・構文
mysqli_close( link )

・引数
| 引数 | 説明 |
| --- | --- |
| link | mysqli_connect関数で接続した MySQL への接続リソース。 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | bool |
| 値の説明 | MySQL の切断に成功した場合：TRUE / MySQL の切断に失敗した場合：FALSE |

```
mysqli_close( link )
```

### ページ 5：12. 7. MYSQLi関数

■mysqli_connect関数、mysqli_close関数
データベース接続と切断のみ行う例

Sample69.php

【補足1】
die関数は、引数のメッセージを表示後、スクリプトを終了します。
全く同じ関数として、exit関数があります。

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

### ページ 6：12. 7. MYSQLi関数

■mysqli_select_db関数
mysqli_select_db関数は、使用するデータベースを選択します。
途中でDBを変更したり、接続時にDBを指定しなかった場合に使用します。

・構文
mysqli_select_db( link, dbname )

・引数
| 引数 | 説明 |
| --- | --- |
| link | mysqli_connect関数で接続した MySQL への接続リソース。 |
| dbname | 接続するデータベース名 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | bool |
| 値の説明 | データベースの選択に成功した場合：TRUE / データベースの選択に失敗した場合：FALSE |

```
mysqli_select_db( link, dbname )
```

### ページ 7：12. 7. MYSQLi関数

■mysqli_select_db関数
mysqli_select_db関数を使用した例

Sample70.php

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

### ページ 8：12. 7. MYSQLi関数

■mysqli_set_charset関数
mysqli_set_charset関数は、現在の接続における、デフォルトの文字セットを設定します。

・構文
mysqli_set_charset ( link, charset )

・引数
| 引数 | 説明 |
| --- | --- |
| link | mysqli_connect関数で接続した MySQL への接続リソース。 |
| charset | デフォルトとして設定する文字セット。 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | bool |
| 値の説明 | 設定に成功した場合：TRUE / 失敗した場合：FALSE（※スライド原文では「MySQL の切断に成功した場合：TRUE / 失敗した場合：FALSE」と記載） |

```
mysqli_set_charset ( link, charset )
```

### ページ 9：12. 7. MYSQLi関数

■mysqli_set_charset関数
mysqli_set_charset関数を使用した例

Sample71.php

【補足1】
上記、接続・文字コード変更・切断の処理は、以降のサンプルでは毎回使用していきます。
（このサンプルを雛型に作成していきましょう。）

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

### ページ 10：12. 7. MYSQLi関数

■mysqli_query関数
mysqli_query関数は、データベース上でクエリ（SQL）を実行する関数です。

・構文
mysqli_query( link, query )

・引数
| 引数 | 説明 |
| --- | --- |
| link | mysqli_connect関数で接続した MySQL への接続リソース。 |
| query | SQL文 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | mixed |
| 値の説明 | 成功した場合：実行したSQL文によって異なる。・SELECT, SHOW, EXPLAIN, DESCRIBE ⇒ SQLの結果セット（mysqli_resultクラス）が返される。・それ以外 ⇒ TRUE / 失敗した場合：FALSE |

```
mysqli_query( link, query )
```

### ページ 11：12. 7. MYSQLi関数

■mysqli_error関数
直近のMySQL関数からのエラー文字列を返します。

・構文
mysqli_error ( link )

・引数
| 引数 | 説明 |
| --- | --- |
| link | mysqli_connect関数で接続した MySQL への接続リソース。 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | string |
| 値の説明 | 直近のエラーの内容を文字列で返します。エラーが発生していない場合は、空文字列となります。 |

```
mysqli_error ( link )
```

### ページ 12：12. 7. MYSQLi関数

■mysqli_query関数
mysqli_query関数を使用した例（Insertの場合）

Sample73.php

★Insert文を編集して実行し、他にもレコードを追加しておきましょう。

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

### ページ 13：12. 7. MYSQLi関数

■mysqli_query関数
mysqli_query関数を使用した例（Updateの場合）

Sample72.php

★SQLが変わっただけで使い方はInsertと同じです。同様にDeleteも試してみましょう。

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

### ページ 14：12. 7. MYSQLi関数

■mysqli_query関数
mysqli_query関数を使用した例（Selectの場合）

Sample74.php

説明は次ページ以降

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

### ページ 15：12. 7. MYSQLi関数

■mysqli_query関数
Sample74を実行すると、以下のように表示されます。
`Array ( [id] => 1 [name] => 田中 [age] => 26 [address] => 東京都 )`
`Array ( [id] => 2 [name] => 鈴木 [age] => 35 [address] => 千葉県 )`
`Array ( [id] => 3 [name] => 山田 [age] => 32 [address] => 埼玉県 )`

各行が$rowの中身なので、$rowはmembersテーブルの各レコードを、連想配列に置き換えたような形になっているのがわかります。

この仕組みを説明する上で、11行目の mysqli_fetch_assoc について知る必要があるのですが、その前に fetch と言う操作を下図でイメージしてください。

[図解] Selectの結果、$resには表形式のデータ（結果セット：id, name, age, address の3行：1 田中 26 東京都 / 2 鈴木 35 千葉県 / 3 山田 32 埼玉県）が入っているイメージ。fetchは「次の行にカーソルを移動させてその行のデータを取り出す操作。無い場合には『Null』が返ってくる」。カーソルが1行目→2行目→3行目→Nullへと順に移動する矢印で示されている。※結果セットを扱う上で、カーソルの概念と、無い場合に Null となる仕組みの理解が重要。

### ページ 16：12. 7. MYSQLi関数

■mysqli_fetch_assoc関数
連想配列として結果の行を取得します。

・構文
mysqli_fetch_assoc( result )

・引数
| 引数 | 説明 |
| --- | --- |
| result | mysqli_query関数で取得した、select 等の結果セット |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | array |
| 値の説明 | 次の行のレコードを連想配列で返します。キーが各カラム名となります。次の行が無い（最下行）の場合には、Nullを返します。 |

```
mysqli_fetch_assoc( result )
```

### ページ 17：12. 7. MYSQLi関数

■mysqli_fetch_assoc関数
Sample74を以下の様に変更し、連想配列として扱えることを確認しましょう。

Sample75.php
（次ページへ続く）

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

### ページ 18：12. 7. MYSQLi関数

■mysqli_fetch_assoc関数
Sample75.php（続き）

[図解] 実行結果としてHTMLテーブル（id, name, age, address 列に 1 田中 26 東京都 / 2 鈴木 35 千葉県 / 3 山田 32 埼玉県）が表示される。
結果は左図のようにテーブル形式となり、確かに各セルには $row からキー指定で取り出した値が入ることが確認できます。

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

### ページ 19：12. 7. MYSQLi関数

■mysqli_fetch_row関数
（数値添え字の）配列として結果の行を取得します。
mysqli_fetch_assocと使い方は同じですが、カラム名をキーにした連想配列ではなく、数字をキーにした通常の配列で扱いたい時に使用します。

・構文
mysqli_fetch_row( result )

・引数
| 引数 | 説明 |
| --- | --- |
| result | mysqli_query関数で取得した、select 等の結果セット |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | array |
| 値の説明 | 次の行のレコードを配列で返します。次の行が無い（最下行）の場合には、Nullを返します。 |

```
mysqli_fetch_row( result )
```

### ページ 20：12. 7. MYSQLi関数

■mysqli_fetch_row関数
mysqli_fetch_row関数を使用した例

Sample76.php
[図解] 実行結果として数値添字の配列が表示される：
`Array ( [0] => 1 [1] => 田中 [2] => 26 [3] => 東京都 )`
`Array ( [0] => 2 [1] => 鈴木 [2] => 35 [3] => 千葉県 )`
`Array ( [0] => 3 [1] => 山田 [2] => 32 [3] => 埼玉県 )`

★Sample74と見比べてみましょう。（実行結果は右上図）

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

### ページ 21：12. 7. MYSQLi関数

■mysqli_num_rows関数
SQLの実行結果の行数を取得します。

・構文
mysqli_num_rows( result )

・引数
| 引数 | 説明 |
| --- | --- |
| result | mysqli_query関数で取得した、select 等の結果セット |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | int |
| 値の説明 | 結果セットの行数を返します |

```
mysqli_num_rows( result )
```

### ページ 22：12. 7. MYSQLi関数

■mysqli_num_rows関数
mysqli_num_rows関数を使用した例

Sample77.php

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

