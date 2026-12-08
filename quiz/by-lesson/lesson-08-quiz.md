# 📝 第8回：[LAMP基礎] PHP Programing 3 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第8回 まとめノート](../../notes/by-lesson/lesson-08.md)
- 収録単元: 3 単元 ／ 問題数: **11 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 12-7. MySQLi関数（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/12-07-mysqli-functions.md) ｜ [📄 テキスト](../../text/lamp-basics/12-07-mysqli-functions.md)

### 問1（通し #1）【選択】

`mysqli_fetch_assoc($res)` と `mysqli_fetch_row($res)` の違いとして正しいものはどれか？

- A. mysqli_fetch_assoc はカラム名をキーにした連想配列、mysqli_fetch_row は数値添字の配列を返す
- B. mysqli_fetch_assoc は数値添字の配列、mysqli_fetch_row は連想配列を返す
- C. mysqli_fetch_assoc は全行を一度に返し、mysqli_fetch_row は1行ずつ返す
- D. mysqli_fetch_assoc は行数を返し、mysqli_fetch_row はレコードを返す

<details><summary>答えと解説</summary>

**答え:** A. mysqli_fetch_assoc はカラム名をキーにした連想配列、mysqli_fetch_row は数値添字の配列を返す

assoc（associative）は連想配列（`$row["name"]` など）、row は数値添字配列（`$row[1]` など）で1行を取得します。

</details>

### 問2（通し #2）【穴埋め】

MySQLへの接続を確立するには mysqli_connect を使い、SQLを実行するには [ ____ ] を使う。

<details><summary>答えと解説</summary>

**答え:** mysqli_query

`mysqli_query($con, $sql)` で接続リソースに対してSQL文を発行します。

</details>

### 問3（通し #3）【選択】

`while ($row = mysqli_fetch_assoc($res))` のループが終了する条件として正しいものはどれか？

- A. 次の行が無くなり mysqli_fetch_assoc() が Null を返したとき
- B. 1行目を取得し終えたとき
- C. mysqli_close() が呼ばれたとき
- D. 結果セットの行数が 0 より大きいとき

<details><summary>答えと解説</summary>

**答え:** A. 次の行が無くなり mysqli_fetch_assoc() が Null を返したとき

fetchはカーソルを次の行へ進めて取り出し、最下行の次（データが無い場合）に Null を返すため while ループが終了します。

</details>

### 問4（通し #4）【記述】

SELECT文の結果セット `$res` に含まれる行数を取得するMySQLi関数名を答えよ。

<details><summary>答えと解説</summary>

**答え:** mysqli_num_rows

`mysqli_num_rows($res)` で結果セットの行数を整数で取得できます。

</details>

## 12-8. ファイルシステム関数（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/12-08-filesystem-functions.md) ｜ [📄 テキスト](../../text/lamp-basics/12-08-filesystem-functions.md)

### 問1（通し #5）【選択】

`fopen()` で既存のファイルの中身を消さずに末尾へ追記したい場合に指定するモードはどれか？

- A. a
- B. w
- C. r
- D. x

<details><summary>答えと解説</summary>

**答え:** A. a

モード `a`（append）はファイルポインタを末尾に置き、中身をリセットせずに追記します（ファイルが無ければ新規作成）。`w` は中身をリセットします。

</details>

### 問2（通し #6）【穴埋め】

CSVファイルから1行を読み込んで配列に変換するには fgetcsv を使い、配列をCSV形式でファイルに書き込むには [ ____ ] を使う。

<details><summary>答えと解説</summary>

**答え:** fputcsv

`fputcsv($file, $data)` は配列をカンマ区切りなどのCSV形式に変換してファイルへ書き込みます。

</details>

### 問3（通し #7）【選択】

日本語を含むCSVを `fgetcsv()` で読み込んだ際、「村」などの文字の直後のカンマがエスケープされて列がズレてしまう現象を何と呼ぶか？

- A. 5C問題
- B. 2038年問題
- C. クロスサイトスクリプティング
- D. 文字化け例外

<details><summary>答えと解説</summary>

**答え:** A. 5C問題

文字コードのバイト列にバックスラッシュと同じ 0x5C が含まれることで起きる「5C問題」と呼ばれ、ロケール設定（setlocale）などで対策します。

</details>

### 問4（通し #8）【記述】

`fopen()` で開いたテキストファイル `$file` から1行ずつ読み込むための関数名を答えよ。

<details><summary>答えと解説</summary>

**答え:** fgets

`while ($line = fgets($file))` のようにして1行ずつ読み込みます。

</details>

## 12-9. その他の関数（第8回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/12-09-other-functions.md) ｜ [📄 テキスト](../../text/lamp-basics/12-09-other-functions.md)

### 問1（通し #9）【選択】

PHPで別のページ（`./toppage.html`）へリダイレクトするための正しい記述はどれか？

- A. header("Location: ./toppage.html");
- B. redirect("./toppage.html");
- C. isset("./toppage.html");
- D. htmlspecialchars("./toppage.html");

<details><summary>答えと解説</summary>

**答え:** A. header("Location: ./toppage.html");

header() 関数で `Location:` レスポンスヘッダを送信することで指定URLへリダイレクトできます。

</details>

### 問2（通し #10）【穴埋め】

ユーザー入力をそのまま画面出力すると `<script>` タグが実行されるXSS攻撃の危険があるため、[ ____ ] 関数でHTML特殊文字をエスケープする。

<details><summary>答えと解説</summary>

**答え:** htmlspecialchars

htmlspecialchars() は `<` や `>` などのHTML特殊文字を安全な文字実体参照へ変換し、スクリプト実行を防ぎます。

</details>

### 問3（通し #11）【選択】

`isset($a, $b)` が TRUE を返す条件として正しいものはどれか？

- A. $a と $b の両方が存在し、どちらも NULL でないとき
- B. $a と $b のどちらか一方が NULL でないとき
- C. $a と $b がどちらも空文字列でないとき
- D. $a と $b が等しいとき

<details><summary>答えと解説</summary>

**答え:** A. $a と $b の両方が存在し、どちらも NULL でないとき

isset() に複数の引数を渡した場合、全ての変数が存在し NULL 以外の値を持つときだけ TRUE を返します。

</details>
