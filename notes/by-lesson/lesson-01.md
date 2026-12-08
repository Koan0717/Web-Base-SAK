# 📗 第1回：[LAMP基礎] LAMP まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第1回 確認問題](../../quiz/by-lesson/lesson-01-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] LAMP環境の構築
- [ ] Linuxの基本的なコマンド操作

## 📘 LAMP講座 基礎 / 1. LAMPの概要

> [📄 完全テキスト](../../text/lamp-basics/01-lamp-overview.md) ｜ [📘 単元別ノート](../lamp-basics/01-lamp-overview.md)

### 📌 単元要約

データベース連携Webアプリケーションを開発するためのオープンソース構成「LAMP」（Linux・Apache・MySQL・PHP/Perl/Python）の概要と利点、派生構成（WAMP・LAPP・WISAなど）を学ぶ単元です。さらにクライアントPCのブラウザからWebサーバ・言語エンジン・DBサーバへ至るHTTP通信とSQL処理の流れ、およびアーキテクチャー・カーネル・シェル・プラットフォーム・Linuxディストリビューションなどの基礎用語を押さえます。

### 📝 要点サマリー

- LAMPはLinux（OS）、Apache（Webサーバ）、MySQL（DBサーバ）、PHP/Perl/Python（プログラミング言語）の頭文字から成るオープンソース構成
- 4要素すべてが無償のオープンソースであり、多くのレンタルサーバで動作保証されているため安価にWebアプリを構築できる
- WAMP（Windows）、LAPP（PostgreSQL）、LAMR（Ruby）、WISA（Microsoft系）などLAMPからの派生・対抗用語がある
- クライアント→Webサーバ→言語エンジン→DBサーバの順でHTTPリクエストとSQL文が処理され、HTTPレスポンスとしてブラウザに表示される
- カーネルはOSの中核としてハードウェアを直接制御し、シェルはその外側でユーザー操作に応じてアプリを起動・切り替えする
- ディストリビューションはパッケージ群をOSとしてインストールできるようまとめたもので、Debian系（Ubuntu/KNOPPIX等）やRPM系（Red Hat/Fedora/CentOS等）がある

### 💻 重要コマンド・コード例

（コード例なし）

### 📖 重要用語の解説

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

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 2-3. Linuxコマンドの使用方法

> [📄 完全テキスト](../../text/lamp-basics/02-03-linux-commands.md) ｜ [📘 単元別ノート](../lamp-basics/02-03-linux-commands.md)

### 📌 単元要約

Linuxの日常運用・開発に必須となる基本コマンドを体系的に学ぶ単元です。ファイル出力（cat/head/tail）、ディレクトリ操作（pwd/cd/ls/mkdir/mv/cp/rmdir/rm/touch）、権限管理（chmod/chown）、検索（find/grep）、プロセス確認（ps）、ユーザー・グループ管理（groupadd/useradd/passwd/userdel/su/exit）、およびアーカイブ・ダウンロード（tar/wget）の書式と主要オプションを網羅します。

### 📝 要点サマリー

- ファイル出力には cat（全体・連結）、head（先頭10行）、tail（末尾10行、-fで追記監視）を使う
- ディレクトリ・ファイル操作は pwd・cd・ls（-alで隠しファイル含む詳細）、mkdir -p、mv、cp -r、rmdir、rm -r、touch を使う
- chmod は記号表記（u/g/o/a、+/-/=、r/w/x）または数字表記（444など）でパーミッションを変更し、chown はroot権限で所有者を変更する
- find はディレクトリ配下を再帰的に条件検索（-name、-type f/d/l、-mtime など）、grep は正規表現でファイル内容を行検索（-i/-c/-n/-v/-E）する
- ps aux で実行中プロセスを確認でき、`ps aux | grep httpd` のようにパイプと組み合わせてデーモン稼働を確認する
- ユーザー・グループ管理には groupadd/groupdel、useradd/userdel -r、passwd（-l/-u）、su -（環境初期化して切替）、exit を使う
- tar は c（作成）・x（展開）・t（一覧）に f（ファイル名）・v（詳細）・z（gzip）・j（bzip2）を組み合わせて使い、wget はURLからファイルをダウンロードする

### 💻 重要コマンド・コード例

**ページ2（2. 3. Linuxコマンドの使用方法）**

```
cat sample1.txt
```

**ページ2（2. 3. Linuxコマンドの使用方法）**

```
cat -n sample2.txt
```

**ページ2（2. 3. Linuxコマンドの使用方法）**

```
cat sample1.txt sample2.txt > sample3.txt
```

**ページ3（2. 3. Linuxコマンドの使用方法）**

```
head sample1.txt
```

**ページ3（2. 3. Linuxコマンドの使用方法）**

```
head -n 20 sample2.txt
```

**ページ4（2. 3. Linuxコマンドの使用方法）**

```
tail sample1.txt
```

**ページ4（2. 3. Linuxコマンドの使用方法）**

```
tail -n 20 sample2.txt
```

**ページ5（2. 3. Linuxコマンドの使用方法）**

```
pwd
```

**ページ5（2. 3. Linuxコマンドの使用方法）**

```
cd [オプション] [移動先ディレクトリ]
```

**ページ6（2. 3. Linuxコマンドの使用方法）**

```
ls [オプション] [ファイル名/ディレクトリ名]
```

**ページ7（2. 3. Linuxコマンドの使用方法）**

```
ls -alt file
```

**ページ7（2. 3. Linuxコマンドの使用方法）**

```
ls -al
```

**ページ8（2. 3. Linuxコマンドの使用方法）**

```
mkdir -p japan/aichi/nagoya
```

**ページ9（2. 3. Linuxコマンドの使用方法）**

```
mv japan tokyo
```

**ページ9（2. 3. Linuxコマンドの使用方法）**

```
mv tokyo/aichi ./
```

**ページ10（2. 3. Linuxコマンドの使用方法）**

```
cp sample3.txt sample4.txt
```

**ページ10（2. 3. Linuxコマンドの使用方法）**

```
cp -r tokyo hokkaido
```

**ページ11（2. 3. Linuxコマンドの使用方法）**

```
rmdir -p japan/aichi/nagoya
```

**ページ12（2. 3. Linuxコマンドの使用方法）**

```
rm -r japan/aichi
```

**ページ13（2. 3. Linuxコマンドの使用方法）**

```
touch anything
```

**ページ14（2. 3. Linuxコマンドの使用方法）**

```
chmod [オプション] アクセス権 ファイル名
```

**ページ15（2. 3. Linuxコマンドの使用方法）**

```
chmod ug+w anything
```

**ページ15（2. 3. Linuxコマンドの使用方法）**

```
chmod a+x anything
```

**ページ15（2. 3. Linuxコマンドの使用方法）**

```
chmod 444 anything
```

**ページ16（2. 3. Linuxコマンドの使用方法）**

```
find [検索ディレクトリ] [検索式]
```

**ページ17（2. 3. Linuxコマンドの使用方法）**

```
find . -name '*.log' -print
```

**ページ17（2. 3. Linuxコマンドの使用方法）**

```
find /var/log/cups/ -type f -print
```

**ページ18（2. 3. Linuxコマンドの使用方法）**

```
grep [オプション] 検索パターン [ファイル名]
```

**ページ19（2. 3. Linuxコマンドの使用方法）**

```
grep -i 'usb' /var/log/messages*
```

**ページ19（2. 3. Linuxコマンドの使用方法）**

```
grep -ci 'usb' /var/log/messages*
```

**ページ20（2. 3. Linuxコマンドの使用方法）**

```
ps aux
```

**ページ20（2. 3. Linuxコマンドの使用方法）**

```
ps aux | grep httpd
```

**ページ21（2. 3. Linuxコマンドの使用方法）**

```
groupadd bgroup
```

**ページ21（2. 3. Linuxコマンドの使用方法）**

```
groupdel bgroup
```

**ページ22（2. 3. Linuxコマンドの使用方法）**

```
groupadd cgroup
```

**ページ22（2. 3. Linuxコマンドの使用方法）**

```
useradd -e 01/12/13 -G cgroup jerry
```

**ページ22（2. 3. Linuxコマンドの使用方法）**

```
chage -l jerry
```

**ページ23（2. 3. Linuxコマンドの使用方法）**

```
passwd
```

**ページ24（2. 3. Linuxコマンドの使用方法）**

```
userdel -r jerry
```

**ページ25（2. 3. Linuxコマンドの使用方法）**

```
chown apache sample3.txt
```

**ページ26（2. 3. Linuxコマンドの使用方法）**

```
su -
```

**ページ27（2. 3. Linuxコマンドの使用方法）**

```
su cyberam
```

**ページ27（2. 3. Linuxコマンドの使用方法）**

```
whoami
```

**ページ27（2. 3. Linuxコマンドの使用方法）**

```
exit
```

**ページ28（2. 3. Linuxコマンドの使用方法）**

```
tar [オプション] [ファイル名/ディレクトリ名]
```

**ページ29（2. 3. Linuxコマンドの使用方法）**

```
tar cvf etc.tar /etc
```

**ページ29（2. 3. Linuxコマンドの使用方法）**

```
tar xvf etc.tar
```

**ページ29（2. 3. Linuxコマンドの使用方法）**

```
tar cvfz etc.tar.gz /etc
```

**ページ29（2. 3. Linuxコマンドの使用方法）**

```
tar tf etc.tar.gz
```

**ページ30（2. 3. Linuxコマンドの使用方法）**

```
wget ftp://ftp.jaist.ac.jp/pub/apache/httpd/httpd-2.2.17.tar.gz
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| cat / head / tail | ファイル内容を表示するコマンド。catは全行出力・連結、headは先頭10行、tailは末尾10行（-fで追記監視）。 |
| pwd / cd / ls | カレントディレクトリの絶対パス表示（pwd）、移動（cd）、ファイル一覧表示（ls -alなど）。 |
| mkdir / rmdir / rm | ディレクトリ作成（mkdir -p）、空ディレクトリ削除（rmdir -p）、ファイル・ディレクトリ削除（rm -rf）。 |
| mv / cp / touch | 移動・名前変更（mv）、コピー（cp -r/-p）、空ファイル作成・タイムスタンプ更新（touch）。 |
| chmod / chown | アクセス権変更（chmod u/g/o/a +/-/= r/w/x または数字表記）と、所有者変更（chown、rootのみ実行可）。 |
| find | 指定ディレクトリ以下を再帰的に検索するコマンド（-name、-type、-mtime、-perm、-user 等）。 |
| grep | ファイルや標準入力から正規表現パターンに一致する行を検索するコマンド（-i/-c/-n/-v/-E）。 |
| ps | 現在実行中のプロセスを表示するコマンド（ps aux、ps -ef など）。 |
| useradd / userdel / passwd | ユーザー作成（useradd -G/-e等）、削除（userdel -rでホームも削除）、パスワード変更・ロック（passwd -l/-u）。 |
| groupadd / groupdel | 新規グループ作成（groupadd -g）と既存グループ削除（groupdel、プライマリグループ利用中は不可）。 |
| su / exit | 別ユーザーへの一時切替（su - で環境も初期化、省略時はroot）と、ログイン中シェルからのログアウト（exit）。 |
| tar | アーカイブの作成（c）・展開（x）・一覧（t）を行うコマンド。fでファイル指定、zでgzip、jでbzip2圧縮解凍。 |
| wget | Web/FTPのURLを指定してファイルをダウンロードするコマンド。途中再開や再帰ダウンロードにも対応。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 2-6. Linux標準エディタ

> [📄 完全テキスト](../../text/lamp-basics/02-06-linux-standard-editor.md) ｜ [📘 単元別ノート](../lamp-basics/02-06-linux-standard-editor.md)

### 📌 単元要約

LinuxやUnix系OS全般で動作する標準テキストエディタ「vi」の基本操作を学ぶ単元です。コマンドモードと入力モードの切り替え（i/a/oなど）、カーソル移動（h/j/k/l、0/$、G）、削除・コピー・貼り付け（x/dd/yy/pと回数指定）、保存・終了（:w/:wq/:q!）、検索・置換（/、:%s/A/B/g）、および:setや.exrcによる環境設定を体系的に押さえます。

### 📝 要点サマリー

- viはLinux/Unix全バージョンで動作するCUI標準エディタで、大文字・小文字を区別し「コマンドモード」と「入力モード」を持つ
- 入力モードへの切り替えには i（前）、a（後）、I（行頭）、A（行末）、o（下に空行）、O（上に空行）を使う
- 移動コマンドは h（左）・j（下）・k（上）・l（右）、0（行頭）、$（行末）、G（最終行）、nG/:n（n行目）
- 編集コマンドは x（1文字削除）、dd（行削除）、yy（行コピー）、p/P（貼り付け）があり、5ddのように数値で回数指定できる
- 保存・終了は :w（上書き保存）、:wq / ZZ / :x（保存して終了）、:q!（保存せず強制終了）を使う
- 検索は /<パターン>・?<パターン>（n/Nで次・逆方向）、全体置換は :%s/A/B/g を使用する
- :set number などの設定は終了時に消えるため、永続化する場合はホームディレクトリの .exrc に「:」を除いて記述する

### 💻 重要コマンド・コード例

**ページ3（2. 6. Linux標準エディタ）**

```
i / I / a / A / o / O
```

**ページ4（2. 6. Linux標準エディタ）**

```
Ctrl-B / Ctrl-F / h / l / k / j / 0 / $ / b / w / H / L / G / nG / :n
```

**ページ5（2. 6. Linux標準エディタ）**

```
5h
```

**ページ5（2. 6. Linux標準エディタ）**

```
5dd
```

**ページ6（2. 6. Linux標準エディタ）**

```
:q
```

**ページ6（2. 6. Linux標準エディタ）**

```
:q!
```

**ページ6（2. 6. Linux標準エディタ）**

```
:wq
```

**ページ6（2. 6. Linux標準エディタ）**

```
:w
```

**ページ6（2. 6. Linux標準エディタ）**

```
:e!
```

**ページ6（2. 6. Linux標準エディタ）**

```
:r<ファイル名>
```

**ページ6（2. 6. Linux標準エディタ）**

```
:!<コマンド>
```

**ページ6（2. 6. Linux標準エディタ）**

```
:e <ファイル名>
```

**ページ6（2. 6. Linux標準エディタ）**

```
:e! <ファイル名>
```

**ページ7（2. 6. Linux標準エディタ）**

```
/<パターン>
```

**ページ7（2. 6. Linux標準エディタ）**

```
?<パターン>
```

**ページ7（2. 6. Linux標準エディタ）**

```
:noh
```

**ページ7（2. 6. Linux標準エディタ）**

```
:%s/A/B
```

**ページ7（2. 6. Linux標準エディタ）**

```
:%s/A/B/g
```

**ページ8（2. 6. Linux標準エディタ）**

```
:set number
```

**ページ8（2. 6. Linux標準エディタ）**

```
:set nonumber
```

**ページ8（2. 6. Linux標準エディタ）**

```
:set autoindent
```

**ページ8（2. 6. Linux標準エディタ）**

```
:set ts=<タブ幅>
```

**ページ8（2. 6. Linux標準エディタ）**

```
set nu
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| vi | Linux/Unix系OS全般で動作する標準スクリーンエディタ。コマンドモードと入力モードの2つのモードを持つ。 |
| i / a / o | viで入力モードへ切り替えるコマンド。iはカーソル前、aはカーソル後、oはカレント行の下に空行を挿入して入力開始。 |
| h / j / k / l | viのカーソル移動コマンド。それぞれ左（←）・下（↓）・上（↑）・右（→）に1文字移動する。 |
| dd / yy / p | viの行編集コマンド。ddはカレント行を削除、yyはカレント行をバッファにコピー、pはカーソル位置の後に貼り付け。 |
| :wq / ZZ / :q! | viの保存・終了コマンド。:wqとZZは保存して終了、:q!は編集内容を保存せずに強制終了する。 |
| /<パターン> / :%s/A/B/g | viの検索・置換コマンド。/<パターン>は後方検索、:%s/A/B/gはファイル内の文字列AをBにすべて置換する。 |
| :set number | viで行番号を表示するコマンド。非表示は :set nonumber。 |
| .exrc | ホームディレクトリ内に置くviの設定ファイル。setオプションを「:」を除いて記述すると常に有効になる。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
