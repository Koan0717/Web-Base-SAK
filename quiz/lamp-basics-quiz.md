# LAMP講座 基礎 確認問題

> [📚 総合目次](../README.md)
- 収録単元: 22 単元 ／ 問題数: **84 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 1. LAMPの概要（第1回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/01-lamp-overview.md) ｜ [📄 テキスト](../text/lamp-basics/01-lamp-overview.md)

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

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/02-03-linux-commands.md) ｜ [📄 テキスト](../text/lamp-basics/02-03-linux-commands.md)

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

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/02-06-linux-standard-editor.md) ｜ [📄 テキスト](../text/lamp-basics/02-06-linux-standard-editor.md)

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

## 11-1. PHPの基本文法（第4回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/11-01-php-basic-syntax.md) ｜ [📄 テキスト](../text/lamp-basics/11-01-php-basic-syntax.md)

### 問1（通し #17）【選択】

PHPでブラウザの表示上ではなく、出力されるHTMLソースコード上で改行させるために文字列に含める記号はどれか。

- A. <br>
- B. \n
- C. ;
- D. //

<details><summary>答えと解説</summary>

**答え:** B. \n

<br>はブラウザの表示上で改行するHTMLタグであり、ソースコード上で改行するには改行コード「\n」を使用します。

</details>

### 問2（通し #18）【穴埋め】

PHPで複数行にわたるコメントを記述するときは、[ ____ ] で囲む。

<details><summary>答えと解説</summary>

**答え:** /* */

PHPでは「//」と「#」が1行コメント、「/* ... */」が複数行コメント（C形式）です。

</details>

### 問3（通し #19）【選択】

ダブルクォーテーションとシングルクォーテーションの違いとして正しいものはどれか。

- A. ダブルクォーテーションはHTMLタグを出力できない
- B. シングルクォーテーションは1文字しか囲めない
- C. ダブルクォーテーション内では変数の内容が反映されるが、シングルクォーテーション内では変数名自体が文字列になる
- D. シングルクォーテーション内では変数の内容が反映されるが、ダブルクォーテーション内では反映されない

<details><summary>答えと解説</summary>

**答え:** C. ダブルクォーテーション内では変数の内容が反映されるが、シングルクォーテーション内では変数名自体が文字列になる

ダブルクォーテーションは文字列内の変数を認識して展開しますが、シングルクォーテーションは変数を展開せずそのまま出力します。

</details>

### 問4（通し #20）【穴埋め】

ヒアドキュメントで文字列を終了するとき、指定した終端IDは [ ____ ] に配置し、余分な空白を入れないようにする。

<details><summary>答えと解説</summary>

**答え:** 行頭

ヒアドキュメントは「<<<ID」で始まり、同じIDを行頭に置いて「ID;」で閉じます。

</details>

## 11-2. 変数の演算子①（第4回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/11-02-variable-operators-1.md) ｜ [📄 テキスト](../text/lamp-basics/11-02-variable-operators-1.md)

### 問1（通し #21）【選択】

PHPの変数名として正しいものはどれか。

- A. $1sample
- B. sample1
- C. $_sample1
- D. $sample-1

<details><summary>答えと解説</summary>

**答え:** C. $_sample1

変数名は先頭に「$」が必須で、$の直後はアルファベットかアンダースコア「_」でなければなりません。ハイフン「-」は使用できません。

</details>

### 問2（通し #22）【選択】

$a = 10; echo $a++; と実行した場合、画面に出力される値と、実行後の $a の値の組み合わせとして正しいものはどれか。

- A. 出力: 10、実行後の$a: 11
- B. 出力: 11、実行後の$a: 11
- C. 出力: 10、実行後の$a: 10
- D. 出力: 11、実行後の$a: 10

<details><summary>答えと解説</summary>

**答え:** A. 出力: 10、実行後の$a: 11

後置加算（$a++）は現在の値（10）を返してから、変数 $a に1を加えるため、出力は10、その後の $a は11になります。

</details>

### 問3（通し #23）【穴埋め】

PHPで文字列の後ろに別の文字列を追加して再代入する複合演算子は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** .=

$a .= "太郎"; は $a = $a . "太郎"; と同じ意味になります。

</details>

### 問4（通し #24）【穴埋め】

PHPで20を3で割った「余り」を求める算術演算子は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** %

剰余演算子「%」を使うと、20 % 3 の結果として余りの 2 が得られます。

</details>

## 11-3. データ型とデバッグ関数（第4回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/11-03-data-types-and-debug-functions.md) ｜ [📄 テキスト](../text/lamp-basics/11-03-data-types-and-debug-functions.md)

### 問1（通し #25）【選択】

PHPのデータ型のうち、「スカラー型」に分類されないものはどれか。

- A. integer
- B. string
- C. boolean
- D. array

<details><summary>答えと解説</summary>

**答え:** D. array

array（配列型）と object（オブジェクト型）は「複合型」に分類されます。

</details>

### 問2（通し #26）【選択】

変数の構造と値だけでなく、データ型やサイズまで詳細に表示したい場合に使うデバッグ関数はどれか。

- A. echo
- B. print
- C. var_dump
- D. print_r

<details><summary>答えと解説</summary>

**答え:** C. var_dump

var_dump() は print_r() の詳細版で、型（int, stringなど）や文字数・要素数もあわせて出力します。

</details>

### 問3（通し #27）【穴埋め】

echo とは異なり、複数の引数を指定できず戻り値として常に 1 を返す出力命令は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** print

int print ( string ) は引数を1つだけ受け取り、常に1を返します。

</details>

## 11-4. 変数と配列（第4回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/11-04-variables-and-arrays.md) ｜ [📄 テキスト](../text/lamp-basics/11-04-variables-and-arrays.md)

### 問1（通し #28）【選択】

$drinks = ["お茶", "コーヒー", "コーラ"]; と定義したとき、"コーラ" を取り出す記述はどれか。

- A. $drinks[3]
- B. $drinks[2]
- C. $drinks[1]
- D. $drinks["コーラ"]

<details><summary>答えと解説</summary>

**答え:** B. $drinks[2]

配列のインデックス番号は 0 から始まるため、0番目が"お茶"、1番目が"コーヒー"、2番目が"コーラ"になります。

</details>

### 問2（通し #29）【穴埋め】

連想配列でキーと値を対応付けて定義するときに使う記号は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** =>

["りんご" => "100円"] のように「=>」を使ってキーと値を紐づけます。

</details>

### 問3（通し #30）【選択】

PHPで配列を作成する構文として正しいものの組み合わせはどれか。

- A. array() と []
- B. list() と {}
- C. array() と ()
- D. map() と []

<details><summary>答えと解説</summary>

**答え:** A. array() と []

PHPでは array() 関数または短縮構文の角括弧 [] を使って配列・連想配列を作成します。

</details>

## 11-5. 変数と演算子②（第4回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/11-05-variables-and-operators-2.md) ｜ [📄 テキスト](../text/lamp-basics/11-05-variables-and-operators-2.md)

### 問1（通し #31）【選択】

$a = 10; のとき、結果が TRUE になる比較式はどれか。

- A. $a === "10"
- B. $a !== "10"
- C. $a <> 10
- D. $a > 15

<details><summary>答えと解説</summary>

**答え:** B. $a !== "10"

$a は整数型(int)の10、"10" は文字列型(string)なので型が異なり、!==（値または型が異なる）は TRUE になります。

</details>

### 問2（通し #32）【穴埋め】

PHP7で追加された宇宙船演算子 <=> を使って 10 <=> 15 を評価すると、戻り値は [ ____ ] になる。

<details><summary>答えと解説</summary>

**答え:** -1

左辺(10)が右辺(15)より小さいため、-1 が返されます。

</details>

### 問3（通し #33）【選択】

論理演算子 and / or / xor を使って変数へ代入する際に注意すべきことはどれか。

- A. 代入演算子「=」より優先度が低いため、() で囲む必要がある
- B. 数値型にしか使えない
- C. PHP7以降では廃止された
- D. 結果が常に文字列になる

<details><summary>答えと解説</summary>

**答え:** A. 代入演算子「=」より優先度が低いため、() で囲む必要がある

and / or / xor は「=」より優先度が低いため、$a = (true and true); のように括弧で囲まないと意図しない結果になります。

</details>

## 11-6. 制御構造（第5回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/11-06-control-structures.md) ｜ [📄 テキスト](../text/lamp-basics/11-06-control-structures.md)

### 問1（通し #34）【選択】

条件式が最初から false であっても、最低1回はループ内の処理が実行される反復構文はどれか。

- A. for文
- B. while文
- C. do..while文
- D. foreach文

<details><summary>答えと解説</summary>

**答え:** C. do..while文

do..while文はループの最後で終了条件をチェックするため、最低1回の実行が保証されます。

</details>

### 問2（通し #35）【選択】

配列 [100, 200, "xyz", 400] を foreach で合計する際、"xyz" を飛ばして 400 を加算したい場合に使用する命令はどれか。

- A. exit;
- B. return;
- C. break;
- D. continue;

<details><summary>答えと解説</summary>

**答え:** D. continue;

continue はその回の残りの処理をスキップして次のループへ進むため、100+200+400=700 になります。break はループ自体を中断し、exit はスクリプト全体を終了します。

</details>

### 問3（通し #36）【穴埋め】

switch 文の各 case の末尾に [ ____ ] を書き忘れると、後続の case の処理も続けて実行されてしまう。

<details><summary>答えと解説</summary>

**答え:** break;

break; で switch 文を抜けないと、一致した case 以降の処理がすべて実行（フォールスルー）されます。

</details>

### 問4（通し #37）【穴埋め】

連想配列 $arr のキーを $k、値を $v としてループ処理するときは、foreach ($arr as [ ____ ]) と書く。

<details><summary>答えと解説</summary>

**答え:** $k => $v

連想配列の foreach は「foreach (連想配列 as キー => 値)」の形式で記述します。

</details>

## 11-7. その他の演算子（第5回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/11-07-other-operators.md) ｜ [📄 テキスト](../text/lamp-basics/11-07-other-operators.md)

### 問1（通し #38）【選択】

$a = ["a"=>"みかん", "b"=>"りんご"]; $b = ["b"=>"りんご", "a"=>"みかん"]; のとき、$a == $b と $a === $b の結果はそれぞれどうなるか。

- A. 両方 TRUE
- B. == は TRUE、=== は FALSE
- C. == は FALSE、=== は TRUE
- D. 両方 FALSE

<details><summary>答えと解説</summary>

**答え:** B. == は TRUE、=== は FALSE

キーと値のペアは同じなので == は TRUE になりますが、並び順が異なるため === は FALSE になります。

</details>

### 問2（通し #39）【穴埋め】

PHPで式の前に付けることでエラーメッセージの出力を抑制できる演算子は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** @

エラー制御演算子「@」は変数や関数呼び出しなどの前に付けてエラー出力を抑制します。

</details>

### 問3（通し #40）【選択】

バッククォートによる実行演算子と等価なPHP関数はどれか。

- A. var_dump()
- B. shell_exec()
- C. file()
- D. include()

<details><summary>答えと解説</summary>

**答え:** B. shell_exec()

バッククォート（`dir /b` や `ls`）による実行演算子は shell_exec 関数と等価です。

</details>

## 11-8. 定義済み変数とGET・POST（第5回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/11-08-predefined-variables-get-post.md) ｜ [📄 テキスト](../text/lamp-basics/11-08-predefined-variables-get-post.md)

### 問1（通し #41）【選択】

GETリクエストとPOSTリクエストの違いとして正しいものはどれか。

- A. GETはURLの末尾にパラメータが付くが、POSTは付かない
- B. POSTはURLの末尾にパラメータが付くが、GETは付かない
- C. GETは連想配列にならないが、POSTは連想配列になる
- D. POSTは数値しか送信できない

<details><summary>答えと解説</summary>

**答え:** A. GETはURLの末尾にパラメータが付くが、POSTは付かない

GETリクエストではURL末尾に「?num1=111&num2=222」のように付与されますが、POSTリクエストではURL末尾には付きません。

</details>

### 問2（通し #42）【穴埋め】

HTMLのチェックボックスで複数の値をPHPへ配列として送信するには、name属性を [ ____ ] のように末尾に角括弧を付けて指定する。

<details><summary>答えと解説</summary>

**答え:** fruits[]

name="fruits[]" のように末尾に [] を付けることで、選択された複数の値が配列として $_GET["fruits"] などに格納されます。

</details>

### 問3（通し #43）【選択】

POSTリクエストでアップロードされたファイルの情報が格納されるPHPの定義済み変数はどれか。

- A. $_POST
- B. $_FILES
- C. $_SERVER
- D. $_ENV

<details><summary>答えと解説</summary>

**答え:** B. $_FILES

$_FILES はPOSTリクエストでアップロードされたファイルの情報が格納される定義済み変数です。

</details>

## 11-9. 定数（第5回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/11-09-constants.md) ｜ [📄 テキスト](../text/lamp-basics/11-09-constants.md)

### 問1（通し #44）【選択】

PHPの定数に関する説明として正しいものはどれか。

- A. 参照するときだけ先頭に「$」を付ける
- B. 宣言時も参照時も先頭に「$」を付けない
- C. プログラムの途中で何度でも値を書き換えられる
- D. 配列を定数として定義することはできない

<details><summary>答えと解説</summary>

**答え:** B. 宣言時も参照時も先頭に「$」を付けない

定数は変数と異なり、define() での宣言時も参照時も先頭に「$」を付けず、値の書き換えもできません。

</details>

### 問2（通し #45）【穴埋め】

処理中のファイルの存在するディレクトリを取得するマジック定数は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** __DIR__

__DIR__ は dirname(__FILE__) と同じで、そのファイルが存在するディレクトリパスを表します。

</details>

### 問3（通し #46）【選択】

PHPのマジック定数（__FILE__ など）の特徴として正しいものはどれか。

- A. 大文字と小文字を区別しない
- B. 左右のアンダースコアは1つずつである
- C. 使う前に define() で宣言する必要がある
- D. 常に同じ固定値を返す

<details><summary>答えと解説</summary>

**答え:** A. 大文字と小文字を区別しない

マジック定数は左右にアンダースコアを2つずつ付け、大文字・小文字を区別せず、使われる場所によって値が変化します。

</details>

## 11-10. 外部ファイルの読み込み（第5回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/11-10-external-file-loading.md) ｜ [📄 テキスト](../text/lamp-basics/11-10-external-file-loading.md)

### 問1（通し #47）【選択】

指定した外部ファイルが存在しない場合に Fatal Error を発生させて処理を停止させる文はどれか。

- A. include
- B. include_once
- C. require
- D. echo

<details><summary>答えと解説</summary>

**答え:** C. require

require（および require_once）は読み込み失敗時に Fatal Error となり処理が停止します。include は Warning を出して続行します。

</details>

### 問2（通し #48）【穴埋め】

同じ外部ファイルを複数回読み込むことによる関数の再定義エラーを防ぐため、1回だけ読み込むには require の代わりに [ ____ ] を使う。

<details><summary>答えと解説</summary>

**答え:** require_once

require_once（または include_once）を使うと、すでに読み込み済みのファイルは再読み込みされません。

</details>

### 問3（通し #49）【選択】

include 文で存在しないファイルを読み込もうとしたときの挙動として正しいものはどれか。

- A. Warning を出力するが、処理は続行される
- B. Fatal Error を出力して処理が停止する
- C. エラーも警告も一切出ない
- D. 空のファイルが自動作成される

<details><summary>答えと解説</summary>

**答え:** A. Warning を出力するが、処理は続行される

include 文は読み込み失敗時に Warning を出力しつつ、後続の処理を続行します。

</details>

## 12-1. 関数とは（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/12-01-what-are-functions.md) ｜ [📄 テキスト](../text/lamp-basics/12-01-what-are-functions.md)

### 問1（通し #50）【選択】

PHPで `$a = print("Hello"); var_dump($a);` を実行したとき、`var_dump($a)` の出力結果として正しいものはどれか？

- A. int(1)
- B. string(5) "Hello"
- C. int(5)
- D. bool(true)

<details><summary>答えと解説</summary>

**答え:** A. int(1)

print関数は引数の文字列を画面に出力しますが、戻り値としては引数に関わらず常に整数（int）の 1 を返します。

</details>

### 問2（通し #51）【穴埋め】

関数に与える条件のことを [ ____ ] といい、関数を実行した結果として呼び出し元に返される値のことを戻り値という。

<details><summary>答えと解説</summary>

**答え:** 引数

関数は「引数（ひきすう）」を受け取り、処理を行って「戻り値」を返します。

</details>

### 問3（通し #52）【選択】

PHP公式ドキュメントの関数定義 `print ( string $arg ) : int` の読み方として正しいものはどれか？

- A. string型の引数を受け取り、int型の戻り値を返す
- B. int型の引数を受け取り、string型の戻り値を返す
- C. 引数は無く、int型の戻り値を返す
- D. string型の引数を受け取り、戻り値は無い（void）

<details><summary>答えと解説</summary>

**答え:** A. string型の引数を受け取り、int型の戻り値を返す

括弧内が引数の型と名前（string $arg）、コロン（:）の後ろが戻り値の型（int）を表します。

</details>

### 問4（通し #53）【記述】

関数に戻り値が無いことを示す型表記をアルファベット4文字で答えよ。

<details><summary>答えと解説</summary>

**答え:** void

戻り値が無い関数の戻り値の型は void と表記されます。

</details>

## 12-2. 文字列関数（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/12-02-string-functions.md) ｜ [📄 テキスト](../text/lamp-basics/12-02-string-functions.md)

### 問1（通し #54）【選択】

`$str = "abcdefghijk"; echo substr($str, 4, 3);` の実行結果として正しいものはどれか？

- A. efg
- B. def
- C. efgh
- D. hijk

<details><summary>答えと解説</summary>

**答え:** A. efg

substrの開始位置は0から数えるため、4は5文字目の 'e' を指します。そこから3文字分なので 'efg' となります。

</details>

### 問2（通し #55）【穴埋め】

カンマ区切りの文字列を配列に分割するには [ ____ ] 関数を使い、逆に配列の要素を指定文字で連結して1つの文字列にするには implode 関数を使う。

<details><summary>答えと解説</summary>

**答え:** explode

explode(delimiter, string) は文字列を配列に分割し、implode(glue, pieces) は配列を文字列に連結します。

</details>

### 問3（通し #56）【選択】

`str_replace("_", "", "abc_def_ghi", $count);` を実行した後の `$count` の値として正しいものはどれか？

- A. 2
- B. 3
- C. 9
- D. 11

<details><summary>答えと解説</summary>

**答え:** A. 2

str_replace の第4引数には置換が行われた箇所の個数が格納されます。"_" は2箇所あるため 2 になります。

</details>

### 問4（通し #57）【選択】

日本語などのマルチバイト文字列の「文字数」を正確に調べたいときに使う関数はどれか？

- A. mb_strlen()
- B. strlen()
- C. strstr()
- D. substr()

<details><summary>答えと解説</summary>

**答え:** A. mb_strlen()

strlen() はバイト数を返すため、マルチバイト文字の文字数を調べる場合は mb_strlen() を使用します。

</details>

### 問5（通し #58）【記述】

`explode(",", "apple,banana,orange", 2)` の戻り値の配列の要素 [1] に入る文字列を答えよ。

<details><summary>答えと解説</summary>

**答え:** banana,orange

limit に 2 を指定すると要素数が2に制限され、最後の要素に残り全ての文字列（banana,orange）が入ります。

</details>

## 12-3. 数値関数（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/12-03-numeric-functions.md) ｜ [📄 テキスト](../text/lamp-basics/12-03-numeric-functions.md)

### 問1（通し #59）【選択】

`is_numeric("100")` の戻り値として正しいものはどれか？

- A. TRUE
- B. FALSE
- C. 100
- D. エラーになる

<details><summary>答えと解説</summary>

**答え:** A. TRUE

is_numeric() は数値だけでなく、"100" のような数値形式の文字列に対しても TRUE を返します。

</details>

### 問2（通し #60）【穴埋め】

小数の端数を切り捨てたいときは [ ____ ] 関数を使い、指定した桁数で丸めたいときは round 関数を使う。

<details><summary>答えと解説</summary>

**答え:** floor

floor() は引数を超えない最大の整数（切り捨て）を返します。

</details>

### 問3（通し #61）【選択】

`round(9.8765, 3, PHP_ROUND_HALF_EVEN)` の結果として正しいものはどれか？

- A. 9.876
- B. 9.877
- C. 9.88
- D. 10

<details><summary>答えと解説</summary>

**答え:** A. 9.876

PHP_ROUND_HALF_EVEN（偶数丸め）では、小数第4位が5のとき、小数第3位が偶数になる方向（6）へ丸められます。

</details>

### 問4（通し #62）【記述】

10以上15以下のランダムな整数を生成するPHPの関数呼び出しを記述せよ。

<details><summary>答えと解説</summary>

**答え:** rand(10, 15)

rand(min, max) は min 以上 max 以下の整数乱数を返します。

</details>

## 12-4. 配列関数（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/12-04-array-functions.md) ｜ [📄 テキスト](../text/lamp-basics/12-04-array-functions.md)

### 問1（通し #63）【選択】

`$arr = [10, "hello", [1, 2, 3]]; echo count($arr, COUNT_RECURSIVE);` の出力結果として正しいものはどれか？

- A. 6
- B. 3
- C. 5
- D. 4

<details><summary>答えと解説</summary>

**答え:** A. 6

外側の配列の3要素（10, "hello", 内側配列）に加え、内側配列の3要素（1, 2, 3）も再帰的にカウントされるため合計6になります。

</details>

### 問2（通し #64）【穴埋め】

配列を昇順にソートするには sort 関数を使い、降順（逆順）にソートするには [ ____ ] 関数を使う。

<details><summary>答えと解説</summary>

**答え:** rsort

rsort() は配列の要素を降順に並び替えます。

</details>

### 問3（通し #65）【選択】

`array_unique(["apple", "banana", "apple", "orange", "banana"])` の結果として正しいものはどれか？

- A. [0 => "apple", 1 => "banana", 3 => "orange"]
- B. [0 => "apple", 1 => "banana", 2 => "orange"]
- C. ["orange"]
- D. TRUE

<details><summary>答えと解説</summary>

**答え:** A. [0 => "apple", 1 => "banana", 3 => "orange"]

array_unique() は重複を削除した新しい配列を返しますが、元のキーは振り直されず初めの要素のキー（orangeは3）が保持されます。

</details>

### 問4（通し #66）【記述】

配列 `$arr` の中から値 `"日本"` を検索してそのキーを取得する関数名を答えよ。

<details><summary>答えと解説</summary>

**答え:** array_search

array_search(needle, haystack) は指定した値を配列から検索し、対応する最初のキーを返します。

</details>

## 12-5. 日付・時刻関数（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/12-05-date-time-functions.md) ｜ [📄 テキスト](../text/lamp-basics/12-05-date-time-functions.md)

### 問1（通し #67）【選択】

Unixタイムスタンプの基準となる日時として正しいものはどれか？

- A. 1970年1月1日 0時0分0秒
- B. 2000年1月1日 0時0分0秒
- C. 1900年1月1日 0時0分0秒
- D. 1980年1月1日 0時0分0秒

<details><summary>答えと解説</summary>

**答え:** A. 1970年1月1日 0時0分0秒

Unixタイムスタンプ（Unix Epoch）は1970年1月1日 0時0分0秒からの経過秒数です。

</details>

### 問2（通し #68）【穴埋め】

date() で「2020/02/14 09:43:11」のようにゼロ埋め2桁で年月日・24時間表記の時分秒を出力するフォーマット文字列は `"Y/m/d [ ____ ]:i:s"` である。

<details><summary>答えと解説</summary>

**答え:** H

大文字の H は24時間単位で先頭にゼロをつける（00〜23）フォーマット文字です。

</details>

### 問3（通し #69）【選択】

`mktime(0, 0, 0, 3, 0, 2020)` が表す日付として正しいものはどれか？

- A. 2020年2月29日
- B. 2020年3月1日
- C. 2020年2月28日
- D. エラーになる

<details><summary>答えと解説</summary>

**答え:** A. 2020年2月29日

mktime() の日（day）に0を指定すると前月の最終日になります。2020年は閏年のため2月29日になります。

</details>

### 問4（通し #70）【記述】

英文形式の文字列 `"+5 day"` をUnixタイムスタンプに変換するPHPの関数名を答えよ。

<details><summary>答えと解説</summary>

**答え:** strtotime

strtotime("+5 day") のように英文形式の日付・相対表現をタイムスタンプに変換できます。

</details>

## 12-6. ユーザー定義関数（第7回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/12-06-user-defined-functions.md) ｜ [📄 テキスト](../text/lamp-basics/12-06-user-defined-functions.md)

### 問1（通し #71）【穴埋め】

PHPでユーザー定義関数を宣言するキーワードは [ ____ ] であり、呼び出し元へ値を返すには return を使う。

<details><summary>答えと解説</summary>

**答え:** function

`function 関数名($引数) { ... }` の形式で独自の関数を定義します。

</details>

### 問2（通し #72）【選択】

PHPにおける変数のスコープ（有効範囲）の説明として正しいものはどれか？

- A. 関数の外で定義した変数に、関数の中からそのままアクセスすることはできない
- B. 関数の外で定義した変数は、どの関数の中からでも自由にアクセスできる
- C. 関数の中で定義した変数は、別の関数の中からも自由にアクセスできる
- D. 関数の中で定義した変数は、関数を呼び出した後なら関数の外からアクセスできる

<details><summary>答えと解説</summary>

**答え:** A. 関数の外で定義した変数に、関数の中からそのままアクセスすることはできない

PHPでは関数内の変数と関数外の変数のスコープが明確に分かれており、互いに直接アクセスすることはできません。

</details>

### 問3（通し #73）【記述】

2つの引数 `$x`, `$y` を受け取り、その合計を戻り値として返す関数 `calc` をPHPで定義せよ。

<details><summary>答えと解説</summary>

**答え:** function calc($x, $y) { return $x + $y; }

`function` で関数名と引数を定義し、`return` で計算結果を返します。

</details>

## 12-7. MySQLi関数（第8回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/12-07-mysqli-functions.md) ｜ [📄 テキスト](../text/lamp-basics/12-07-mysqli-functions.md)

### 問1（通し #74）【選択】

`mysqli_fetch_assoc($res)` と `mysqli_fetch_row($res)` の違いとして正しいものはどれか？

- A. mysqli_fetch_assoc はカラム名をキーにした連想配列、mysqli_fetch_row は数値添字の配列を返す
- B. mysqli_fetch_assoc は数値添字の配列、mysqli_fetch_row は連想配列を返す
- C. mysqli_fetch_assoc は全行を一度に返し、mysqli_fetch_row は1行ずつ返す
- D. mysqli_fetch_assoc は行数を返し、mysqli_fetch_row はレコードを返す

<details><summary>答えと解説</summary>

**答え:** A. mysqli_fetch_assoc はカラム名をキーにした連想配列、mysqli_fetch_row は数値添字の配列を返す

assoc（associative）は連想配列（`$row["name"]` など）、row は数値添字配列（`$row[1]` など）で1行を取得します。

</details>

### 問2（通し #75）【穴埋め】

MySQLへの接続を確立するには mysqli_connect を使い、SQLを実行するには [ ____ ] を使う。

<details><summary>答えと解説</summary>

**答え:** mysqli_query

`mysqli_query($con, $sql)` で接続リソースに対してSQL文を発行します。

</details>

### 問3（通し #76）【選択】

`while ($row = mysqli_fetch_assoc($res))` のループが終了する条件として正しいものはどれか？

- A. 次の行が無くなり mysqli_fetch_assoc() が Null を返したとき
- B. 1行目を取得し終えたとき
- C. mysqli_close() が呼ばれたとき
- D. 結果セットの行数が 0 より大きいとき

<details><summary>答えと解説</summary>

**答え:** A. 次の行が無くなり mysqli_fetch_assoc() が Null を返したとき

fetchはカーソルを次の行へ進めて取り出し、最下行の次（データが無い場合）に Null を返すため while ループが終了します。

</details>

### 問4（通し #77）【記述】

SELECT文の結果セット `$res` に含まれる行数を取得するMySQLi関数名を答えよ。

<details><summary>答えと解説</summary>

**答え:** mysqli_num_rows

`mysqli_num_rows($res)` で結果セットの行数を整数で取得できます。

</details>

## 12-8. ファイルシステム関数（第8回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/12-08-filesystem-functions.md) ｜ [📄 テキスト](../text/lamp-basics/12-08-filesystem-functions.md)

### 問1（通し #78）【選択】

`fopen()` で既存のファイルの中身を消さずに末尾へ追記したい場合に指定するモードはどれか？

- A. a
- B. w
- C. r
- D. x

<details><summary>答えと解説</summary>

**答え:** A. a

モード `a`（append）はファイルポインタを末尾に置き、中身をリセットせずに追記します（ファイルが無ければ新規作成）。`w` は中身をリセットします。

</details>

### 問2（通し #79）【穴埋め】

CSVファイルから1行を読み込んで配列に変換するには fgetcsv を使い、配列をCSV形式でファイルに書き込むには [ ____ ] を使う。

<details><summary>答えと解説</summary>

**答え:** fputcsv

`fputcsv($file, $data)` は配列をカンマ区切りなどのCSV形式に変換してファイルへ書き込みます。

</details>

### 問3（通し #80）【選択】

日本語を含むCSVを `fgetcsv()` で読み込んだ際、「村」などの文字の直後のカンマがエスケープされて列がズレてしまう現象を何と呼ぶか？

- A. 5C問題
- B. 2038年問題
- C. クロスサイトスクリプティング
- D. 文字化け例外

<details><summary>答えと解説</summary>

**答え:** A. 5C問題

文字コードのバイト列にバックスラッシュと同じ 0x5C が含まれることで起きる「5C問題」と呼ばれ、ロケール設定（setlocale）などで対策します。

</details>

### 問4（通し #81）【記述】

`fopen()` で開いたテキストファイル `$file` から1行ずつ読み込むための関数名を答えよ。

<details><summary>答えと解説</summary>

**答え:** fgets

`while ($line = fgets($file))` のようにして1行ずつ読み込みます。

</details>

## 12-9. その他の関数（第8回）

> 復習リンク: [📘 単元勉強ノート](../notes/lamp-basics/12-09-other-functions.md) ｜ [📄 テキスト](../text/lamp-basics/12-09-other-functions.md)

### 問1（通し #82）【選択】

PHPで別のページ（`./toppage.html`）へリダイレクトするための正しい記述はどれか？

- A. header("Location: ./toppage.html");
- B. redirect("./toppage.html");
- C. isset("./toppage.html");
- D. htmlspecialchars("./toppage.html");

<details><summary>答えと解説</summary>

**答え:** A. header("Location: ./toppage.html");

header() 関数で `Location:` レスポンスヘッダを送信することで指定URLへリダイレクトできます。

</details>

### 問2（通し #83）【穴埋め】

ユーザー入力をそのまま画面出力すると `<script>` タグが実行されるXSS攻撃の危険があるため、[ ____ ] 関数でHTML特殊文字をエスケープする。

<details><summary>答えと解説</summary>

**答え:** htmlspecialchars

htmlspecialchars() は `<` や `>` などのHTML特殊文字を安全な文字実体参照へ変換し、スクリプト実行を防ぎます。

</details>

### 問3（通し #84）【選択】

`isset($a, $b)` が TRUE を返す条件として正しいものはどれか？

- A. $a と $b の両方が存在し、どちらも NULL でないとき
- B. $a と $b のどちらか一方が NULL でないとき
- C. $a と $b がどちらも空文字列でないとき
- D. $a と $b が等しいとき

<details><summary>答えと解説</summary>

**答え:** A. $a と $b の両方が存在し、どちらも NULL でないとき

isset() に複数の引数を渡した場合、全ての変数が存在し NULL 以外の値を持つときだけ TRUE を返します。

</details>
