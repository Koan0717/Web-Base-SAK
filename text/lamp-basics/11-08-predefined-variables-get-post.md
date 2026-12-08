# LAMP講座 基礎 / 11-8. 定義済み変数とGET・POST

- **教科書**: LAMP講座 基礎
- **シラバス区分**: LAMP基礎
- **対応回次**: 第5回
- **ページ数**: 8 ページ
- **取得日時**: 2026-12-08T07:54:45.586Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/lamp-basics/11-08-predefined-variables-get-post.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md)

## 📌 単元の概要

PHPがあらかじめ用意している定義済み変数（$_GET、$_POST、$_COOKIE、$_FILES、$_SESSION、$_SERVERなど）の役割と、HTMLフォームからGET・POSTリクエストで送信されたデータを連想配列として受け取る方法、チェックボックスによる配列送信とisset()による存在確認、開発者ツールでのリクエスト確認手順を学びます。

---

## 11-8. 定義済み変数とGET・POST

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

### ページ 2：11.8. 定義済み変数と GET・POST - PHPでの定義済み変数

■PHPでの定義済み変数
PHPは、実行する全てのスクリプトに定義済みの多くの変数を用意しています。実行するサーバの種類、サーバのバージョンおよび設定などの情報が取得できます。
以下は、定義済み変数の主な一覧となります。

- $_GET：GETリクエストで送信された情報が格納された変数。
- $_POST：POSTリクエストで送信された情報が格納された変数。
- $_COOKIE：COOKIE情報が格納された変数。
- $_FILES：POSTリクエストでアップロードされたファイルの情報が格納された変数。
- $_ENV：PHP実行環境が参照している情報が格納された変数。
- $_REQUEST：$_GET、$_POST、$_COOKIE、$_FILESの情報が格納された変数。
- $_SESSION：現在有効なセッション情報が格納された変数。
- $GLOBALS：グローバルスコープの中で現在利用可能な全ての変数が格納された変数。
- $_SERVER：実行環境で設定された変数が格納された変数。

### ページ 3：11.8. 定義済み変数と GET・POST - $_GETの例（コード）

■$_GETの例
$_GETにはGETリクエストで送られたデータが、連想配列として格納されます。
例えば以下のサンプルを見てみましょう。
Form_Get.html の <input> によって、GETリクエストの num1, num2 に値が設定され、Sample36.php で $_GET["num1"], $_GET["num2"] として取り出します（連想配列として扱う）。

```
<!-- Form_Get.html -->
<html>
<header>
  <meta charset="UTF-8">
</header>
<body>
  <form method="GET" action="Sample31.php">
    num1:<input type="text" name="num1"><br>
    num2:<input type="text" name="num2"><br>
    <input type="submit">
  </form>
</body>
</html>
```

```
<?php
// Sample36.php
echo "num1 => ".$_GET["num1"]."<br>\n";
echo "num2 => ".$_GET["num2"]."<br>\n";
?>
```

### ページ 4：11.8. 定義済み変数と GET・POST - $_GETの例（実行結果）

■$_GETの例
前ページのサンプルの実行例です。
[図解] Form_Get.html で num1 に「111」、num2 に「222」を設定して送信すると、URLが「localhost/php_sample/Sample31.php?num1=111&num2=222」となり、画面に「num1 => 111」「num2 => 222」と表示される。

【補足】
GETリクエストの場合は、URLの末尾で、「?パラメータ1=値1&パラメータ2=値2&・・・」のように指定することでデータが送られます。
これを利用すると、Form_Get.html を用意しなくても確認は可能です。

### ページ 5：11.8. 定義済み変数と GET・POST - $_POSTの例（コード）

■$_POSTの例
$_POSTにはPOSTリクエストで送られたデータが、連想配列として格納されます。
GETの時と同様に、以下のサンプルで確認できます。
Form_Post.html の <input> によってPOSTリクエストの num1, num2 に値が設定され、Sample37.php で $_POST["num1"], $_POST["num2"] として取り出します（連想配列として扱う）。

```
<!-- Form_Post.html -->
<html>
<header>
  <meta charset="UTF-8">
</header>
<body>
  <form method="POST" action="Sample32.php">
    num1:<input type="text" name="num1"><br>
    num2:<input type="text" name="num2"><br>
    <input type="submit">
  </form>
</body>
</html>
```

```
<?php
// Sample37.php
echo "num1 => ".$_POST["num1"]."<br>\n";
echo "num2 => ".$_POST["num2"]."<br>\n";
?>
```

### ページ 6：11.8. 定義済み変数と GET・POST - $_POSTの例（実行結果）

■$_POSTの例
前ページのサンプルの実行例です。
[図解] Form_Post.html で num1 に「100」、num2 に「200」を設定して送信すると、URLは「localhost/php_sample/Sample32.php」のまま（末尾にパラメータが付かない）で、画面に「num1 => 100」「num2 => 200」と表示される。

【補足】
POSTリクエストの場合は、GETの時と違ってURLの末尾にパラメータは付きません。

### ページ 7：11.8. 定義済み変数と GET・POST - フォームから配列を送信する例

■フォームから配列を送信する例
HTMLのチェックボックス等で、配列データを送信したい場合のサンプルです。
name属性に「fruits[]」のように [] を付けることで複数選択された値が配列として送信される。
Sample38.php では isset($_GET["fruits"]) で存在確認してから var_dump している。
isset関数は、変数がセットされている事（NULLでないこと）を調べる関数です。

```
<!-- Form_Checkbox.html -->
<html>
<header>
  <meta charset="UTF-8">
</header>
<body>
  <form method="GET" action="Sample33.php">
    りんご:<input type="checkbox" name="fruits[]" value="apple"><br>
    バナナ:<input type="checkbox" name="fruits[]" value="banana"><br>
    みかん:<input type="checkbox" name="fruits[]" value="orange"><br>
    <input type="submit">
  </form>
</body>
</html>
```

```
<?php
// Sample38.php
if (isset($_GET["fruits"])) {
    var_dump($_GET["fruits"]);
}
?>
```

### ページ 8：11.8. 定義済み変数と GET・POST - 【参考】リクエストヘッダの確認

■【参考】リクエストヘッダの確認
ブラウザの開発者ツールを使うと、GETやPOSTで送られたデータ（ヘッダ情報）を確認できます。
以下はGoogle Chromeの場合の例です。（開発者ツールは「F12」で起動）
[図解] Chrome開発者ツールの操作手順：①Networkタブ選択 → ②ファイル（Sample32.php）を選択 → ③Headersタブ選択 → ④Form Data欄でパラメータ（num1: 100, num2: 200）を確認。
図はPOSTの場合の例です。GETの場合には、「Form Data」ではなく、「Query String Parameters」となります。

