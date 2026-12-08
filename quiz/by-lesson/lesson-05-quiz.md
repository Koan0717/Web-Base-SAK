# 📝 第5回：[LAMP基礎] PHP Programing 1 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第5回 まとめノート](../../notes/by-lesson/lesson-05.md)
- 収録単元: 5 単元 ／ 問題数: **16 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 11-6. 制御構造（第5回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/11-06-control-structures.md) ｜ [📄 テキスト](../../text/lamp-basics/11-06-control-structures.md)

### 問1（通し #1）【選択】

条件式が最初から false であっても、最低1回はループ内の処理が実行される反復構文はどれか。

- A. for文
- B. while文
- C. do..while文
- D. foreach文

<details><summary>答えと解説</summary>

**答え:** C. do..while文

do..while文はループの最後で終了条件をチェックするため、最低1回の実行が保証されます。

</details>

### 問2（通し #2）【選択】

配列 [100, 200, "xyz", 400] を foreach で合計する際、"xyz" を飛ばして 400 を加算したい場合に使用する命令はどれか。

- A. exit;
- B. return;
- C. break;
- D. continue;

<details><summary>答えと解説</summary>

**答え:** D. continue;

continue はその回の残りの処理をスキップして次のループへ進むため、100+200+400=700 になります。break はループ自体を中断し、exit はスクリプト全体を終了します。

</details>

### 問3（通し #3）【穴埋め】

switch 文の各 case の末尾に [ ____ ] を書き忘れると、後続の case の処理も続けて実行されてしまう。

<details><summary>答えと解説</summary>

**答え:** break;

break; で switch 文を抜けないと、一致した case 以降の処理がすべて実行（フォールスルー）されます。

</details>

### 問4（通し #4）【穴埋め】

連想配列 $arr のキーを $k、値を $v としてループ処理するときは、foreach ($arr as [ ____ ]) と書く。

<details><summary>答えと解説</summary>

**答え:** $k => $v

連想配列の foreach は「foreach (連想配列 as キー => 値)」の形式で記述します。

</details>

## 11-7. その他の演算子（第5回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/11-07-other-operators.md) ｜ [📄 テキスト](../../text/lamp-basics/11-07-other-operators.md)

### 問1（通し #5）【選択】

$a = ["a"=>"みかん", "b"=>"りんご"]; $b = ["b"=>"りんご", "a"=>"みかん"]; のとき、$a == $b と $a === $b の結果はそれぞれどうなるか。

- A. 両方 TRUE
- B. == は TRUE、=== は FALSE
- C. == は FALSE、=== は TRUE
- D. 両方 FALSE

<details><summary>答えと解説</summary>

**答え:** B. == は TRUE、=== は FALSE

キーと値のペアは同じなので == は TRUE になりますが、並び順が異なるため === は FALSE になります。

</details>

### 問2（通し #6）【穴埋め】

PHPで式の前に付けることでエラーメッセージの出力を抑制できる演算子は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** @

エラー制御演算子「@」は変数や関数呼び出しなどの前に付けてエラー出力を抑制します。

</details>

### 問3（通し #7）【選択】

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

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/11-08-predefined-variables-get-post.md) ｜ [📄 テキスト](../../text/lamp-basics/11-08-predefined-variables-get-post.md)

### 問1（通し #8）【選択】

GETリクエストとPOSTリクエストの違いとして正しいものはどれか。

- A. GETはURLの末尾にパラメータが付くが、POSTは付かない
- B. POSTはURLの末尾にパラメータが付くが、GETは付かない
- C. GETは連想配列にならないが、POSTは連想配列になる
- D. POSTは数値しか送信できない

<details><summary>答えと解説</summary>

**答え:** A. GETはURLの末尾にパラメータが付くが、POSTは付かない

GETリクエストではURL末尾に「?num1=111&num2=222」のように付与されますが、POSTリクエストではURL末尾には付きません。

</details>

### 問2（通し #9）【穴埋め】

HTMLのチェックボックスで複数の値をPHPへ配列として送信するには、name属性を [ ____ ] のように末尾に角括弧を付けて指定する。

<details><summary>答えと解説</summary>

**答え:** fruits[]

name="fruits[]" のように末尾に [] を付けることで、選択された複数の値が配列として $_GET["fruits"] などに格納されます。

</details>

### 問3（通し #10）【選択】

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

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/11-09-constants.md) ｜ [📄 テキスト](../../text/lamp-basics/11-09-constants.md)

### 問1（通し #11）【選択】

PHPの定数に関する説明として正しいものはどれか。

- A. 参照するときだけ先頭に「$」を付ける
- B. 宣言時も参照時も先頭に「$」を付けない
- C. プログラムの途中で何度でも値を書き換えられる
- D. 配列を定数として定義することはできない

<details><summary>答えと解説</summary>

**答え:** B. 宣言時も参照時も先頭に「$」を付けない

定数は変数と異なり、define() での宣言時も参照時も先頭に「$」を付けず、値の書き換えもできません。

</details>

### 問2（通し #12）【穴埋め】

処理中のファイルの存在するディレクトリを取得するマジック定数は [ ____ ] である。

<details><summary>答えと解説</summary>

**答え:** __DIR__

__DIR__ は dirname(__FILE__) と同じで、そのファイルが存在するディレクトリパスを表します。

</details>

### 問3（通し #13）【選択】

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

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/11-10-external-file-loading.md) ｜ [📄 テキスト](../../text/lamp-basics/11-10-external-file-loading.md)

### 問1（通し #14）【選択】

指定した外部ファイルが存在しない場合に Fatal Error を発生させて処理を停止させる文はどれか。

- A. include
- B. include_once
- C. require
- D. echo

<details><summary>答えと解説</summary>

**答え:** C. require

require（および require_once）は読み込み失敗時に Fatal Error となり処理が停止します。include は Warning を出して続行します。

</details>

### 問2（通し #15）【穴埋め】

同じ外部ファイルを複数回読み込むことによる関数の再定義エラーを防ぐため、1回だけ読み込むには require の代わりに [ ____ ] を使う。

<details><summary>答えと解説</summary>

**答え:** require_once

require_once（または include_once）を使うと、すでに読み込み済みのファイルは再読み込みされません。

</details>

### 問3（通し #16）【選択】

include 文で存在しないファイルを読み込もうとしたときの挙動として正しいものはどれか。

- A. Warning を出力するが、処理は続行される
- B. Fatal Error を出力して処理が停止する
- C. エラーも警告も一切出ない
- D. 空のファイルが自動作成される

<details><summary>答えと解説</summary>

**答え:** A. Warning を出力するが、処理は続行される

include 文は読み込み失敗時に Warning を出力しつつ、後続の処理を続行します。

</details>
