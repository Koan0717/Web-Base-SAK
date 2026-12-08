# 📝 第1回：[LAMP基礎] LAMP 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第1回 まとめノート](../../notes/by-lesson/lesson-01.md)
- 収録単元: 3 単元 ／ 問題数: **16 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 1. LAMPの概要（第1回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/01-lamp-overview.md) ｜ [📄 テキスト](../../text/lamp-basics/01-lamp-overview.md)

### 問1（通し #1）【選択】

LAMPを構成する4つの要素の正しい組み合わせはどれか。

- A. Linux / Apache / MySQL / PHP（またはPerl・Python）
- B. Linux / IIS / MySQL / Python
- C. Windows / Apache / PostgreSQL / PHP
- D. Linux / Apache / Oracle / Ruby

<details><summary>答えと解説</summary>

**答え:** A. Linux / Apache / MySQL / PHP（またはPerl・Python）

LAMPはOSにLinux、WebサーバにApache HTTP Server、DBにMySQL、言語にPHP（またはPerl/Python）を用いるオープンソース構成の頭文字です。

</details>

### 問2（通し #2）【穴埋め】

LAMPのMySQLの代わりにPostgreSQLを用いる構成は [ ____ ]、Linuxの代わりにMicrosoft Windowsを用いる構成はWAMPと呼ばれる。

<details><summary>答えと解説</summary>

**答え:** LAPP

MySQL（M）をPostgreSQL（P）に置き換えた構成をLAPPと呼びます。

</details>

### 問3（通し #3）【選択】

OSの中核としてCPUやメモリなどのハードウェアを直接コントロールするソフトウェアを何と呼ぶか。

- A. シェル
- B. カーネル
- C. ディストリビューション
- D. 言語エンジン

<details><summary>答えと解説</summary>

**答え:** B. カーネル

カーネル（核）はハードウェアを直接制御するOSの中核です。その外側でユーザー操作を受け付けるのがシェル（殻）です。

</details>

### 問4（通し #4）【選択】

クライアントとサーバの通信の流れで、言語エンジンがデータベースサーバに対して行う処理はどれか。

- A. HTTPリクエストのブラウザ表示
- B. リクエスト解析／SQL文送信
- C. ディストリビューションの配布
- D. ハードウェアの直接制御

<details><summary>答えと解説</summary>

**答え:** B. リクエスト解析／SQL文送信

WebサーバからHTTPリクエストを受け取った言語エンジンは、リクエストを解析してデータベースサーバへSQL文を送信します。

</details>

### 問5（通し #5）【記述】

Debian GNU/Linuxをベースとし、CD-ROM 1枚に収められてハードディスクがないシステムでもCD-ROMから起動できるLinuxディストリビューションの名称を答えよ。

<details><summary>答えと解説</summary>

**答え:** KNOPPIX

KNOPPIXはKlaus Knopper氏がDebianをベースに構築した、CD-ROMから起動して利用できるLinuxディストリビューションです。

</details>

## 2-3. Linuxコマンドの使用方法（第1回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/02-03-linux-commands.md) ｜ [📄 テキスト](../../text/lamp-basics/02-03-linux-commands.md)

### 問1（通し #6）【選択】

ログファイルなどの末尾に追加された行をリアルタイムで常に表示し続けるコマンドオプションはどれか。

- A. cat -n
- B. head -f
- C. tail -f
- D. ls -t

<details><summary>答えと解説</summary>

**答え:** C. tail -f

tail コマンドの -f オプションを使うと、ファイルの末尾に追加された行を常に表示し続けます。

</details>

### 問2（通し #7）【穴埋め】

親ディレクトリが存在しない場合でも「japan/aichi/nagoya」のような多階層ディレクトリを一度に作成するには `mkdir [ ____ ] japan/aichi/nagoya` と実行する。

<details><summary>答えと解説</summary>

**答え:** -p

mkdir の -p オプションは、途中の親ディレクトリも同時に作成します。

</details>

### 問3（通し #8）【選択】

カレントディレクトリ以下からファイル名が「.log」で終わるファイルを検索する正しいコマンドはどれか。

- A. find . -name '*.log' -print
- B. grep . -name '*.log'
- C. ls -name '*.log'
- D. find '*.log' -type d

<details><summary>答えと解説</summary>

**答え:** A. find . -name '*.log' -print

find コマンドは `find [検索ディレクトリ] [検索式]` の書式で、-name でファイル名パターンを指定します。

</details>

### 問4（通し #9）【選択】

ユーザーアカウントを削除する際に、そのユーザーのホームディレクトリも同時に削除するコマンドはどれか。

- A. userdel -f jerry
- B. userdel -r jerry
- C. groupdel -r jerry
- D. rm -p jerry

<details><summary>答えと解説</summary>

**答え:** B. userdel -r jerry

userdel に -r オプションを付けると、アカウントと同時にホームディレクトリも削除されます。

</details>

### 問5（通し #10）【穴埋め】

「/etc」ディレクトリ内の全てをgzip方式で圧縮して「etc.tar.gz」を作成するには `tar [ ____ ] etc.tar.gz /etc` と実行する。

<details><summary>答えと解説</summary>

**答え:** cvfz

c（作成）、v（詳細表示）、f（ファイル名指定）、z（gzip圧縮）を組み合わせて `tar cvfz` とします。

</details>

### 問6（通し #11）【記述】

`su` コマンドでユーザーを切り替える際、`-`（ハイフン）を付けた場合と付けない場合の違いを簡潔に答えよ。

<details><summary>答えと解説</summary>

**答え:** 「-」を付けると直接ログインしたときと同様に環境が初期化される。付けない場合は現在の環境をそのままにしてユーザーだけを切り替える。

例：`su -` は環境変数やカレントディレクトリをrootログイン時と同様に初期化して切り替えます。

</details>

## 2-6. Linux標準エディタ（第1回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/02-06-linux-standard-editor.md) ｜ [📄 テキスト](../../text/lamp-basics/02-06-linux-standard-editor.md)

### 問1（通し #12）【選択】

viエディタで、カレント行の下に空白行を挿入してテキスト入力を開始するコマンドはどれか。

- A. i
- B. a
- C. o
- D. O

<details><summary>答えと解説</summary>

**答え:** C. o

小文字の o はカレント行の下に空白行を挿入して入力モードにします（大文字の O は上に空白行を挿入）。

</details>

### 問2（通し #13）【穴埋め】

viエディタで編集中の内容を保存せずに強制終了するには [ ____ ] と入力する。

<details><summary>答えと解説</summary>

**答え:** :q!

:q は未保存時に確認が出ますが、:q! と入力すると編集内容を保存せずに強制終了します。

</details>

### 問3（通し #14）【選択】

viエディタでカーソル位置から5行を削除するコマンドはどれか。

- A. 5dd
- B. 5yy
- C. 5x
- D. d5$

<details><summary>答えと解説</summary>

**答え:** A. 5dd

dd は1行削除であり、前に数値を付けることで回数指定ができます。5dd でカーソル位置から5行削除します。

</details>

### 問4（通し #15）【選択】

viエディタでファイル内の文字列Aをすべて文字列Bに置換するコマンドはどれか。

- A. /A/B
- B. :%s/A/B
- C. :%s/A/B/g
- D. :r A B

<details><summary>答えと解説</summary>

**答え:** C. :%s/A/B/g

:%s/A/B は各行1つだけ置換しますが、末尾に g を付けた :%s/A/B/g で文字列Aを文字列Bにすべて置換します。

</details>

### 問5（通し #16）【記述】

viの :set オプションの設定を終了後も常に有効にするため、ホームディレクトリ内に作成する設定ファイル名を答えよ。

<details><summary>答えと解説</summary>

**答え:** .exrc

ホームディレクトリ内の .exrc ファイルに「set nu」のように「:」を除いて記述しておくと、vi起動時に常に設定が有効になります。

</details>
