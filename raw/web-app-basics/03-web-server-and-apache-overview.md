# 3. WebサーバとApache概要

- 書籍: Webアプリケーション基礎
- シラバス: Webアプリケーション講座 基礎（第9回）
- スライド数: 14枚

## 要約

Webシステムの玄関口となるWebサーバの役割と、代表的なソフトウェアであるApache HTTP Serverの基本を学ぶ単元です。静的配信・バーチャルホスト・ログ管理・リバースプロキシといった基本機能、NginxやIISとの比較、小〜大規模のシステム構成パターン、さらにhttpd.confによるDocumentRootやDirectory設定・構文チェック（apachectl -t）・ログ確認の重要性を解説しています。

## スライド一覧

### p.1 第3章 WebサーバとApache概要

この章で学ぶポイント:
- Webサーバの役割
- Apacheとは何か
- 基本機能（静的配信、リバースプロキシなどの概念）
- アプリとの関係
- 簡単な構成イメージ
- 実務での利用例

### p.2 Webサーバの役割

Webサーバはクライアント（ブラウザ）からのHTTPリクエストを受け取り、静的ファイルは即座に返却、プログラム処理が必要ならAPサーバへ連携します。また、アクセスログ/エラーログ出力、TLS (HTTPS) 終端、IPアドレス制限などのセキュリティ機能も担います。

- ポイント: Webサーバはシステム全体の「玄関口」となる重要な役割

### p.3 Apacheとは何か

正式名称は「Apache HTTP Server」。Apacheソフトウェア財団が管理するOSS。
- **オープンソース**: 無償で利用可能。世界中の開発者がメンテナンスし、情報も豊富。
- **モジュール拡張**: 必要な機能だけをON/OFF。柔軟なサーバ構築が可能。
- **クロスプラットフォーム**: Linux, Windows, macOSなど多様な環境で動作。

### p.4 Apacheの基本機能

- **静的配信**: HTML/CSS/画像を高速にレスポンス
- **バーチャルホスト**: 1台のサーバで複数ドメインを運用
- **ログ管理**: アクセス/エラー記録とローテーション
- **プロキシ/連携**: アプリへの転送や負荷分散 (LB)
- ポイント: 機能は多いが、まずは必要な範囲（静的配信・ログ）から理解を広げる

### p.5 Apacheとアプリケーションの関係

Apache自体はプログラム実行エンジンを持たず、静的コンテンツは自身で返し、PHPなどの動的処理はCGI・FastCGI・モジュール連携（mod_php等）でアプリケーションへ依頼します。

- ポイント: Webサーバとアプリは疎結合（機能ごとの分離）が理想

### p.6 他のWebサーバとの比較

| 製品名 | アーキテクチャ | 得意分野 | 主な用途 |
|---|---|---|---|
| Nginx | イベント駆動（非同期・ノンブロッキング） | 大量同時接続、メモリ消費が少ない | 静的配信、リバースプロキシ、ロードバランサ |
| Apache | プロセス / スレッド（同期・ブロッキング） | 柔軟な機能拡張、動的コンテンツ連携 | 共有レンタルサーバ、汎用Webシステム (LAMP) |
| IIS | OS統合型（カーネルモード処理） | Windowsとの親和性、GUIでの容易な管理 | 社内システム、ASP.NETアプリケーション |

### p.7 構成イメージ

- Client（ブラウザ/スマホアプリ） ⇄ Web Server（Apache HTTPD, Port 80/443 / アクセスログ・エラーログ）
- Web Server ⇄ Application（PHP/Java/Python等 / アプリログ）
- Application ⇄ Database（MySQL/MariaDB/PostgreSQL / スロークエリ・エラーログ）
- ポイント: 不具合時は、まず「どの層のログ」を確認すべきかを判断する

### p.8 実務での利用例

- **小規模 (All-in-One)**: 1台にWeb/App/DBを同居。低コストだが障害時の全停止リスクあり。
- **中規模（分離構成）**: Web/APサーバとDBサーバを分離。性能確保とリスク分散。
- **大規模（分散・冗長化）**: ロードバランサ（LB）配下に複数Web/Appサーバ、DBもクラスタで冗長化。

### p.9 httpd.confとは何か

Apacheの動作全体を制御するテキスト形式の設定ファイル。ディレクティブ（「命令名 値」）で構成され、特定ディレクトリには`<Directory>`セクションタグを使用。バージョン2.4系ではアクセス制御に`Require`ディレクティブを使用する点が特徴。

### p.10 httpd.confの保存場所（OSごとの代表例）

- RHEL / CentOS系: `/etc/httpd/conf/httpd.conf`
- Debian / Ubuntu系: `/etc/apache2/apache2.conf`（sites-enabled/ 配下を読み込む）
- macOS (Homebrew): `/opt/homebrew/etc/httpd/httpd.conf`（Intel版は `/usr/local/etc/httpd/httpd.conf`）
- Windows (公式Zip): `C:\Apache24\conf\httpd.conf`
- FreeBSD: `/usr/local/etc/apache24/httpd.conf`

### p.11 公開ディレクトリ（DocumentRoot）の設定方法

```apache
# 公開ディレクトリの変更
DocumentRoot "/var/www/myapp/public"

<Directory "/var/www/myapp/public">
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

```bash
apachectl -t
```

- ポイント: `Directory`ディレクティブの設定を忘れると、公開ディレクトリを変更しても「403 Forbidden」エラーとなりアクセスできません。

### p.12 よく変更する設定項目

- `Listen / ServerName`: ポート番号やサーバ名の定義
- `Directory / Require`: 公開ディレクトリの権限設定（セキュリティの要）
- `AllowOverride`: `.htaccess`の利用可否（性能と柔軟性のトレードオフ）
- `LogLevel / ErrorLog`: ログの出力レベルと場所
- まとめ: 設定変更は小さく行い、必ず構文チェックを実施してから再起動する。テスト環境での検証を徹底する。

### p.13 ログの基本

- **アクセスログ**: 「誰が・いつ・何を」（リクエスト元IP、アクセス日時、URLパス、ステータスコード）。不正アクセス調査や人気コンテンツ分析に活用。
- **エラーログ**: 「何が起きたか」（サーバ起動/停止、プログラム実行エラー、設定ミス、接続タイムアウト）。トラブル原因特定に活用。
- ポイント: トラブル時はまず「ログを確認する」習慣をつけよう

### p.14 第3章 まとめ

- WebサーバはHTTPの玄関口として機能する
- Apacheは歴史と拡張性を兼ね備えた定番ソフトウェア
- 詳細設定は別資料へ、ここでは役割と構成を確実に押さえる
