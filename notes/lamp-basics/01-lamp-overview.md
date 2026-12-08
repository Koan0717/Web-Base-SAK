# 📘 LAMP講座 基礎 / 1. LAMPの概要 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/01-lamp-overview.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第1回まとめ](../by-lesson/lesson-01.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] LAMP環境の構築
- [ ] Linuxの基本的なコマンド操作

## 📌 単元要約

データベース連携Webアプリケーションを開発するためのオープンソース構成「LAMP」（Linux・Apache・MySQL・PHP/Perl/Python）の概要と利点、派生構成（WAMP・LAPP・WISAなど）を学ぶ単元です。さらにクライアントPCのブラウザからWebサーバ・言語エンジン・DBサーバへ至るHTTP通信とSQL処理の流れ、およびアーキテクチャー・カーネル・シェル・プラットフォーム・Linuxディストリビューションなどの基礎用語を押さえます。

## 📝 要点サマリー

- LAMPはLinux（OS）、Apache（Webサーバ）、MySQL（DBサーバ）、PHP/Perl/Python（プログラミング言語）の頭文字から成るオープンソース構成
- 4要素すべてが無償のオープンソースであり、多くのレンタルサーバで動作保証されているため安価にWebアプリを構築できる
- WAMP（Windows）、LAPP（PostgreSQL）、LAMR（Ruby）、WISA（Microsoft系）などLAMPからの派生・対抗用語がある
- クライアント→Webサーバ→言語エンジン→DBサーバの順でHTTPリクエストとSQL文が処理され、HTTPレスポンスとしてブラウザに表示される
- カーネルはOSの中核としてハードウェアを直接制御し、シェルはその外側でユーザー操作に応じてアプリを起動・切り替えする
- ディストリビューションはパッケージ群をOSとしてインストールできるようまとめたもので、Debian系（Ubuntu/KNOPPIX等）やRPM系（Red Hat/Fedora/CentOS等）がある

## 💻 重要コマンド・コード例

（コード例なし）

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| LAMP | Linux、Apache HTTP Server、MySQL、PHP（またはPerl/Python）を組み合わせたオープンソースのWebアプリ開発環境。 |
| Apache HTTP Server | LAMPの「A」にあたるWeb（HTTP）サーバ。ブラウザからのリクエストを受けてファイルを実行させ結果を表示する。 |
| MySQL | LAMPの「M」にあたるデータベースサーバ。データを保持し、PHPなどを介してWebサーバ側へデータを受け渡す。 |
| PHP | LAMPの「P」にあたるプログラミング言語（言語エンジン）。MySQLや他プログラムとApacheを連携させる。 |
| WAMP / LAPP / LAMR / WISA | LAMPの派生・対抗用語。WAMPはOSがWindows、LAPPはDBがPostgreSQL、LAMRは言語がRuby、WISAはMicrosoft製品群。 |
| アーキテクチャー | 情報システムの設計方法・設計思想、およびそれに基づいて構築されたシステム構造。IT分野ではIBM System/360から広まった。 |
| カーネル | OSの中核（核）としてCPUやメモリなどのハードウェアを直接コントロールするソフトウェアの総称。 |
| シェル | OSのカーネルの外側（殻）で、ユーザーの操作に応じてアプリケーションを起動・切り替えするソフトウェア。 |
| プラットフォーム | ソフトウェアが動作するための土台（基盤）。アプリにとってはOS、OSにとってはCPU等のハードウェアアーキテクチャを指す。 |
| ディストリビューション | Linuxカーネルと各種パッケージ群をOSとして簡単にインストールできるようまとめた配布物（Debian、Ubuntu、Fedora、CentOSなど）。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
