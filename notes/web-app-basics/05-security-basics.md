# 📘 Webアプリケーション基礎 / 5. セキュリティ基礎 勉強ノート

> [📄 完全テキスト](../../text/web-app-basics/05-security-basics.md) ｜ [📝 確認問題](../../quiz/web-app-basics-quiz.md) ｜ [第9回まとめ](../by-lesson/lesson-09.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] HTTP通信の基本的な内容の理解
- [ ] Webアプリケーションの処理の流れを掴む

## 📌 単元要約

Webアプリケーションが直面する脅威と三大脆弱性（XSS・SQLインジェクション・CSRF）、なりすましや情報漏洩のリスク、および具体的な防御策を学ぶ単元です。認証と認可の違い、パスワードのハッシュ化、安全なセッション管理、最小権限の原則やリリース前チェックリストに加え、手続き型mysqliのプリペアドステートメントによるSQLインジェクション対策の実装手順を詳しく解説しています。

## 📝 要点サマリー

- Webアプリの三大脆弱性はXSS（スクリプト注入）、SQLインジェクション（不正SQL注入）、CSRF（意図しない操作の強要）
- セキュリティ対策の4つの柱は「入力検証と出力エスケープ」「CSRFトークン」「常時HTTPS化とCookie属性」「認証と認可の分離」
- 認証（誰であるかの本人確認）と認可（何をしてよいかの権限管理）を明確に区別し、パスワードはbcrypt等でハッシュ化して保存する
- セッションIDはHttpOnly・Secure・SameSite属性の付与とログイン時の再発行（Regenerate）、ログアウト時の確実な無効化で守る
- 最小権限の原則、パスワードのハードコーディング禁止、ログへの機密情報出力禁止、CVE確認によるサプライチェーン管理を徹底する
- SQLインジェクションは文字列結合ではなくプリペアドステートメント（Prepare→Bind→Execute）でSQL構文とデータを分離して防ぐ
- 手続き型mysqliでは接続・utf8mb4設定→mysqli_prepare→mysqli_stmt_bind_param(i/d/s/b)→mysqli_stmt_execute→結果取得→closeの6ステップで実装する

## 💻 重要コマンド・コード例

**ページ9（SQLインジェクションとは）**

```
' OR '1'='1
```

**ページ10（脆弱な実装例）**

```
<?php
  // DB接続（mysqli 手続き型）
  $link = mysqli_connect('localhost', 'user', 'pass', 'db');
  // ユーザーからの入力をそのまま受け取る
  $id = $_POST['id'];
  // 【危険】文字列結合によるSQL構築
  $sql = "SELECT * FROM users WHERE id = '" . $id . "'";
```

**ページ10（脆弱な実装例）**

```
SELECT * FROM users WHERE id = '' OR '1'='1'
```

**ページ12（手続き型mysqliでの安全な実装例）**

```
// 1. DB接続と文字コード設定
$link = mysqli_connect('localhost', 'user', 'pass', 'db');
mysqli_set_charset($link, 'utf8mb4');
// 2. SQLの準備 (?がプレースホルダ)
$sql = "SELECT name, email FROM users WHERE id = ?";
$stmt = mysqli_prepare($link, $sql);
$id = $_POST['id'];
mysqli_stmt_bind_param($stmt, 'i', $id); // 3. パラメータのバインド (i=integer, s=string)
// 4. 実行 と 5. 結果取得
mysqli_stmt_execute($stmt);
$result = mysqli_stmt_get_result($stmt);
while ($row = mysqli_fetch_assoc($result)) {
  print $row['name'];
}
mysqli_stmt_close($stmt); // 6. 後処理（ステートメントと接続を閉じる）
```

**ページ13（bind_paramの詳細）**

```
// 第2引数で型をまとめて指定
// string(名), integer(年齢), string(メール)
mysqli_stmt_bind_param($stmt, 'sis', $name, $age, $email);
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| XSS（クロスサイトスクリプティング） | 悪意あるスクリプトがWebページに混入しブラウザ上で実行される脆弱性。htmlspecialchars等の出力エスケープで対策する。 |
| SQLインジェクション | ユーザ入力がSQL構文の一部として解釈され不正なDB操作が実行される攻撃。プリペアドステートメントで対策する。 |
| CSRF（クロスサイトリクエストフォージェリ） | ログイン済みユーザに罠サイトを踏ませ、送金や退会など意図しない操作を強制させる攻撃。CSRFトークンやSameSite属性で対策する。 |
| 認証 (Authentication) / 認可 (Authorization) | 認証は「誰であるか」の本人確認（ログイン）、認可は「何をしてよいか」のアクセス権限管理。 |
| ハッシュ化 (bcrypt等) | パスワードを元の文字列に戻せない形式に変換してDBに保存する手法。漏洩時の被害を防ぐ。 |
| 最小権限の原則 | DB接続ユーザやアカウントに業務上必要な最小限の権限のみを付与し、DROP等の危険な操作を許可しない設計原則。 |
| プリペアドステートメント | SQL構文をプレースホルダ(?)で先に確定（Prepare）させ、後から型指定して値を割り当てる（Bind）ことでSQLインジェクションを防ぐ仕組み。 |
| mysqli_prepare / mysqli_stmt_bind_param / mysqli_stmt_execute | PHP手続き型mysqliでプリペアドステートメントを準備・バインド（i:整数, d:小数, s:文字列, b:バイナリ）・実行する関数群。 |
| htmlspecialchars | PHPでHTML特殊文字を無害化（エスケープ）し、XSS攻撃を防ぐための関数。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
