# 📘 LAMP講座 基礎 / 12-9. その他の関数 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/12-09-other-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第8回まとめ](../by-lesson/lesson-08.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] データベースへの接続とSQLの実行
- [ ] CSVファイル入出力の実行
- [ ] XSS対策

## 📌 単元要約

Webアプリケーション開発で欠かせない重要な3つのPHP関数（isset, header, htmlspecialchars）を学ぶ単元です。フォーム送信の有無を判定する isset()、Locationヘッダで別ページへリダイレクトする header()、そしてユーザー入力のHTML特殊文字をエスケープしてXSS（クロスサイトスクリプティング）攻撃を防ぐ htmlspecialchars() の役割と実例を習得します。

## 📝 要点サマリー

- isset() は変数が存在し NULL 以外の値を持つかを判定し、GET/POSTパラメータの送信チェックによく使われる
- header() はHTTPレスポンスヘッダを送信する関数で、戻り値は無い（void）
- `header("Location: URL")` を使うことで、条件に応じて別ページへリダイレクトできる
- ユーザーからの入力値をそのまま echo すると、`<script>` タグ等が実行される XSS（クロスサイトスクリプティング）攻撃の危険がある
- htmlspecialchars() でHTML特殊文字をエスケープして単なる文字列に変換することで、XSS攻撃を回避できる

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| isset() | 変数が存在して NULL 以外の値が設定されているかを調べ、TRUE / FALSE を返す関数。 |
| header() | 生のHTTPレスポンスヘッダを送信する関数（戻り値は void）。リダイレクトなどに使う。 |
| Locationヘッダ | リダイレクト先のURLを指定するHTTPレスポンスヘッダ。`header("Location: ./toppage.html");` のように使う。 |
| htmlspecialchars() | HTMLの特殊文字（<, >, & など）をエスケープし、単なる文字列に変換してXSS攻撃を防ぐ関数。 |
| XSS攻撃（クロスサイトスクリプティング） | フォーム等から悪意のあるJavaScriptコードを入力・埋め込み、閲覧者のブラウザ上で任意のプログラムを実行させる攻撃。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
