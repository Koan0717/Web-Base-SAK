# LAMP講座 基礎 / 12-9. その他の関数

- **教科書**: LAMP講座 基礎
- **シラバス区分**: LAMP基礎
- **対応回次**: 第8回
- **ページ数**: 9 ページ
- **取得日時**: 2026-12-08T08:03:31.086Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/lamp-basics/12-09-other-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md)

## 📌 単元の概要

Webアプリケーション開発で欠かせない重要な3つのPHP関数（isset, header, htmlspecialchars）を学ぶ単元です。フォーム送信の有無を判定する isset()、Locationヘッダで別ページへリダイレクトする header()、そしてユーザー入力のHTML特殊文字をエスケープしてXSS（クロスサイトスクリプティング）攻撃を防ぐ htmlspecialchars() の役割と実例を習得します。

---

## 12-9. その他の関数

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

### ページ 2：12. 9. その他の関数

■isset関数
isset関数は、変数に値が設定されているかどうか（NULLでない事）を調べる関数です。

・構文
isset( var [, ... ])

・引数
| 引数 | 説明 |
| --- | --- |
| var | 調べたい変数 |
| ... | 別の変数 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | bool |
| 値の説明 | var が存在して NULL 以外の値をとれば TRUE、そうでなければ FALSE を返します。引数が複数の場合は、全てセットされている時だけTRUEとなります。 |

```
isset( var [, ... ])
```

### ページ 3：12. 9. その他の関数

■isset関数の例
Sample84.php
[図解] テキストボックスに「てすてす」と入力して送信ボタンを押すと、下部に区切り線を挟んで「送信したメッセージは【てすてす】」と表示される。

$_GET["message"]がセットされている事、すなわちボタンがクリックされてGETリクエストが送られたことをチェックしています。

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

### ページ 4：12. 9. その他の関数

■header関数
header関数は、HTTP ヘッダを送信する関数です。

・構文
header( header, [, replace [, http_response_code ] ])

・引数
| 引数 | 説明 |
| --- | --- |
| header | ヘッダ文字列 |
| replace | 前回送信された類似のヘッダが指定された場合に、値を置換するかどうか。（デフォルトはTRUEで置換する。） |
| http_response_code | HTTP レスポンスコードを強制的に指定の値にします。 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | void |
| 値の説明 | 値を返しません |

```
header( header, [, replace [, http_response_code ] ])
```

### ページ 5：12. 9. その他の関数

■header関数の例（リダイレクト）
toppage.html
[図解] 「1 + 1 = [入力欄]」と「送信」ボタンのフォーム画面が表示されている。

まずはこのhtmlファイルを作成してください。
送信ボタンをクリックすると、Sample85.phpを開くようにします。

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

### ページ 6：12. 9. その他の関数

■header関数の例（リダイレクト）
Sample85.php
[図解] toppage.html で、正解（2）を入力して送信した場合、「正解です！」と表示される。

Locationレスポンスヘッダは、リダイレクト先のURLを指定するヘッダ情報です。
この例では、不正解の時とPOST以外のリクエストの時（URLを直で叩いたとき等）に、トップページにリダイレクトするようにしています。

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

### ページ 7：12. 9. その他の関数

■htmlspecialchars関数
htmlspecialchars関数は、HTML特殊文字をエスケープする関数です。

・構文
htmlspecialchars( string, [, flags [, encoding [, double_encode ] ] ])

・引数
| 引数 | 説明 |
| --- | --- |
| string | 変換される文字列 |
| flags | エスケープの種類 |
| encoding | 文字を変換するときに使うエンコーディング |
| double_encode | 2重エンコードをするかどうかの設定。デフォルトはオン。 |

・戻り値
| 項目 | 内容 |
| --- | --- |
| データ型 | string |
| 値の説明 | 変換後の文字列を返します。 |

```
htmlspecialchars( string, [, flags [, encoding [, double_encode ] ] ])
```

### ページ 8：12. 9. その他の関数

■htmlspecialchars関数の例（XSS攻撃対策）
xss.html / Sample86.php

これらのファイルを用意して、以下の文字列を入力して送信すると、下図のような結果となります。
`<script>alert(123)</script>`

[図解] 入力欄に `<script>alert(123)</script>` と入力して送信すると、Sample86.php がそのまま `echo $_POST["message"];` してしまうため、ブラウザ上で JavaScript のアラートダイアログ（「localhost の内容 123」）が実行されてしまう。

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

```
<?php
// XSS攻撃の対象となる
echo $_POST["message"];
?>
```

### ページ 9：12. 9. その他の関数

■htmlspecialchars関数の例（XSS攻撃対策）
前ページで送信した文字列は、Javascriptで記述されたプログラムで、表示されたメッセージはプログラムが実行された結果となっています。
任意のプログラムを実行できるため、悪意のあるユーザが使用すれば簡単に攻撃ができてしまう状態となっています。

htmlspecialchars関数を使って、入力された文字列を意味のあるプログラムから単なる文字列に変換することで、これを回避することができます。

Sample86.php（修正）
[図解] 入力欄に `<script>alert(123)</script>` を送信しても、エスケープされているためスクリプトは実行されず、画面にそのまま `<script>alert(123)</script>` という文字列として安全に表示される。

```
<?php
// エスケープすることでXSS攻撃を回避
echo htmlspecialchars($_POST["message"]);
?>
```

