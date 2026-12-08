# 📘 LAMP講座 基礎 / 11-8. 定義済み変数とGET・POST 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/11-08-predefined-variables-get-post.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第5回まとめ](../by-lesson/lesson-05.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] PHPにおける制御構文の書式理解
- [ ] $_GET, $_POSTの使用方法

## 📌 単元要約

PHPがあらかじめ用意している定義済み変数（$_GET、$_POST、$_COOKIE、$_FILES、$_SESSION、$_SERVERなど）の役割と、HTMLフォームからGET・POSTリクエストで送信されたデータを連想配列として受け取る方法、チェックボックスによる配列送信とisset()による存在確認、開発者ツールでのリクエスト確認手順を学びます。

## 📝 要点サマリー

- PHPには $_GET、$_POST、$_COOKIE、$_FILES、$_SESSION、$_SERVER などの定義済み変数が用意されている。
- $_GET と $_POST には、フォームから送信されたデータが連想配列として格納される。
- GETリクエストはURL末尾に「?パラメータ1=値1&パラメータ2=値2」が付与されるが、POSTリクエストはURLに付かない。
- チェックボックスなどで複数値を配列として送信するには、HTMLの name 属性を「fruits[]」のように指定する。
- isset() 関数を使うと、変数がセットされているか（NULLでないか）を安全に調べられる。
- Chrome開発者ツール（F12）のNetwork→Headersタブで、POSTはForm Data、GETはQuery String Parametersを確認できる。

## 💻 重要コマンド・コード例

**ページ3（11.8. 定義済み変数と GET・POST - $_GETの例（コード））**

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

**ページ3（11.8. 定義済み変数と GET・POST - $_GETの例（コード））**

```
<?php
// Sample36.php
echo "num1 => ".$_GET["num1"]."<br>\n";
echo "num2 => ".$_GET["num2"]."<br>\n";
?>
```

**ページ5（11.8. 定義済み変数と GET・POST - $_POSTの例（コード））**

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

**ページ5（11.8. 定義済み変数と GET・POST - $_POSTの例（コード））**

```
<?php
// Sample37.php
echo "num1 => ".$_POST["num1"]."<br>\n";
echo "num2 => ".$_POST["num2"]."<br>\n";
?>
```

**ページ7（11.8. 定義済み変数と GET・POST - フォームから配列を送信する例）**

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

**ページ7（11.8. 定義済み変数と GET・POST - フォームから配列を送信する例）**

```
<?php
// Sample38.php
if (isset($_GET["fruits"])) {
    var_dump($_GET["fruits"]);
}
?>
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| $_GET | GETリクエストで送信されたパラメータが連想配列として格納される定義済み変数。 |
| $_POST | POSTリクエストで送信されたデータが連想配列として格納される定義済み変数。 |
| $_FILES | POSTリクエストでアップロードされたファイルの情報が格納される定義済み変数。 |
| $_SESSION | 現在有効なセッション情報が格納される定義済み変数。 |
| $_COOKIE | クライアントから送信されたCOOKIE情報が格納される定義済み変数。 |
| $_SERVER | サーバの種類やリクエスト情報など、実行環境で設定された変数が格納される定義済み変数。 |
| isset() | 変数がセットされており、かつ NULL でないことを調べるPHP関数。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
