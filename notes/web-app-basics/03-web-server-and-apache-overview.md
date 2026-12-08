# 📘 Webアプリケーション基礎 / 3. WebサーバとApache概要 勉強ノート

> [📄 完全テキスト](../../text/web-app-basics/03-web-server-and-apache-overview.md) ｜ [📝 確認問題](../../quiz/web-app-basics-quiz.md) ｜ [第9回まとめ](../by-lesson/lesson-09.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] HTTP通信の基本的な内容の理解
- [ ] Webアプリケーションの処理の流れを掴む

## 📌 単元要約

Webシステムの玄関口となるWebサーバの役割と、代表的なソフトウェアであるApache HTTP Serverの基本を学ぶ単元です。静的配信・バーチャルホスト・ログ管理・リバースプロキシといった基本機能、NginxやIISとの比較、小〜大規模のシステム構成パターン、さらにhttpd.confによるDocumentRootやDirectory設定・構文チェック（apachectl -t）・ログ確認の重要性を解説しています。

## 📝 要点サマリー

- Webサーバは静的ファイル配信・APサーバ連携・ログ記録・TLS終端・アクセス制限を担うシステムの「玄関口」
- Apacheはオープンソース・モジュール拡張・クロスプラットフォーム性が特徴で、Nginx（イベント駆動）やIIS（Windows統合）と用途で使い分ける
- Webサーバとアプリは「疎結合」に分離し、CGI・FastCGI・mod_php等で連携するのが理想
- 実務構成は規模に応じて「小規模（All-in-One）→中規模（Web/AppとDB分離）→大規模（LB＋複数Web/App＋DBクラスタ）」へ拡張する
- httpd.confはディレクティブで構成され、DocumentRoot変更時は対になる<Directory>とRequire all grantedの設定が必須（忘れると403 Forbidden）
- 設定変更後は必ず apachectl -t で構文チェック（Syntax OK）を行ってからリロードする
- トラブル時はまずエラーログを確認し、アクセスログは不正アクセス調査や利用分析に活用する

## 💻 重要コマンド・コード例

**ページ11（公開ディレクトリ（DocumentRoot）の設定方法）**

```
# 公開ディレクトリの変更
DocumentRoot "/var/www/myapp/public"

<Directory "/var/www/myapp/public">
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

**ページ11（公開ディレクトリ（DocumentRoot）の設定方法）**

```
apachectl -t
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| Apache HTTP Server | Apacheソフトウェア財団が管理するオープンソースのWebサーバ。モジュール拡張とクロスプラットフォーム性が特徴。 |
| バーチャルホスト | 1台のWebサーバで複数のドメイン・Webサイトを運用する機能。 |
| リバースプロキシ | クライアントからのリクエストを受け取り、背後のAPサーバ（Tomcat等）へ中継する機能。負荷分散やセキュリティ強化に用いる。 |
| Nginx | イベント駆動（非同期・ノンブロッキング）アーキテクチャを採用し、軽量かつ大量同時接続に強いWebサーバ。 |
| IIS (Internet Information Services) | Microsoft製でWindows Serverに標準搭載されるOS統合型のWebサーバ。 |
| httpd.conf | Apacheの動作全体を制御するメイン設定ファイル（Debian/Ubuntu系ではapache2.conf）。 |
| DocumentRoot | Webサーバが外部に公開するルートディレクトリのパスを指定するディレクティブ。 |
| <Directory> / Require | 特定ディレクトリの権限やアクセス制御を定義するセクションとディレクティブ（Apache 2.4系ではRequire all granted等を使用）。 |
| apachectl -t | Apacheの設定ファイルの構文チェックを行うコマンド。Syntax OKを確認してからリロードする。 |
| アクセスログ / エラーログ | 誰がいつどのページを見たかを記録するのがアクセスログ、起動失敗やバグなど内部の問題を記録するのがエラーログ。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
