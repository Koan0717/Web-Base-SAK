# 📝 第7回：[LAMP基礎] PHP Programing 2 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第7回 まとめノート](../../notes/by-lesson/lesson-07.md)
- 収録単元: 6 単元 ／ 問題数: **24 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 12-1. 関数とは（第7回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/12-01-what-are-functions.md) ｜ [📄 テキスト](../../text/lamp-basics/12-01-what-are-functions.md)

### 問1（通し #1）【選択】

PHPで `$a = print("Hello"); var_dump($a);` を実行したとき、`var_dump($a)` の出力結果として正しいものはどれか？

- A. int(1)
- B. string(5) "Hello"
- C. int(5)
- D. bool(true)

<details><summary>答えと解説</summary>

**答え:** A. int(1)

print関数は引数の文字列を画面に出力しますが、戻り値としては引数に関わらず常に整数（int）の 1 を返します。

</details>

### 問2（通し #2）【穴埋め】

関数に与える条件のことを [ ____ ] といい、関数を実行した結果として呼び出し元に返される値のことを戻り値という。

<details><summary>答えと解説</summary>

**答え:** 引数

関数は「引数（ひきすう）」を受け取り、処理を行って「戻り値」を返します。

</details>

### 問3（通し #3）【選択】

PHP公式ドキュメントの関数定義 `print ( string $arg ) : int` の読み方として正しいものはどれか？

- A. string型の引数を受け取り、int型の戻り値を返す
- B. int型の引数を受け取り、string型の戻り値を返す
- C. 引数は無く、int型の戻り値を返す
- D. string型の引数を受け取り、戻り値は無い（void）

<details><summary>答えと解説</summary>

**答え:** A. string型の引数を受け取り、int型の戻り値を返す

括弧内が引数の型と名前（string $arg）、コロン（:）の後ろが戻り値の型（int）を表します。

</details>

### 問4（通し #4）【記述】

関数に戻り値が無いことを示す型表記をアルファベット4文字で答えよ。

<details><summary>答えと解説</summary>

**答え:** void

戻り値が無い関数の戻り値の型は void と表記されます。

</details>

## 12-2. 文字列関数（第7回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/12-02-string-functions.md) ｜ [📄 テキスト](../../text/lamp-basics/12-02-string-functions.md)

### 問1（通し #5）【選択】

`$str = "abcdefghijk"; echo substr($str, 4, 3);` の実行結果として正しいものはどれか？

- A. efg
- B. def
- C. efgh
- D. hijk

<details><summary>答えと解説</summary>

**答え:** A. efg

substrの開始位置は0から数えるため、4は5文字目の 'e' を指します。そこから3文字分なので 'efg' となります。

</details>

### 問2（通し #6）【穴埋め】

カンマ区切りの文字列を配列に分割するには [ ____ ] 関数を使い、逆に配列の要素を指定文字で連結して1つの文字列にするには implode 関数を使う。

<details><summary>答えと解説</summary>

**答え:** explode

explode(delimiter, string) は文字列を配列に分割し、implode(glue, pieces) は配列を文字列に連結します。

</details>

### 問3（通し #7）【選択】

`str_replace("_", "", "abc_def_ghi", $count);` を実行した後の `$count` の値として正しいものはどれか？

- A. 2
- B. 3
- C. 9
- D. 11

<details><summary>答えと解説</summary>

**答え:** A. 2

str_replace の第4引数には置換が行われた箇所の個数が格納されます。"_" は2箇所あるため 2 になります。

</details>

### 問4（通し #8）【選択】

日本語などのマルチバイト文字列の「文字数」を正確に調べたいときに使う関数はどれか？

- A. mb_strlen()
- B. strlen()
- C. strstr()
- D. substr()

<details><summary>答えと解説</summary>

**答え:** A. mb_strlen()

strlen() はバイト数を返すため、マルチバイト文字の文字数を調べる場合は mb_strlen() を使用します。

</details>

### 問5（通し #9）【記述】

`explode(",", "apple,banana,orange", 2)` の戻り値の配列の要素 [1] に入る文字列を答えよ。

<details><summary>答えと解説</summary>

**答え:** banana,orange

limit に 2 を指定すると要素数が2に制限され、最後の要素に残り全ての文字列（banana,orange）が入ります。

</details>

## 12-3. 数値関数（第7回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/12-03-numeric-functions.md) ｜ [📄 テキスト](../../text/lamp-basics/12-03-numeric-functions.md)

### 問1（通し #10）【選択】

`is_numeric("100")` の戻り値として正しいものはどれか？

- A. TRUE
- B. FALSE
- C. 100
- D. エラーになる

<details><summary>答えと解説</summary>

**答え:** A. TRUE

is_numeric() は数値だけでなく、"100" のような数値形式の文字列に対しても TRUE を返します。

</details>

### 問2（通し #11）【穴埋め】

小数の端数を切り捨てたいときは [ ____ ] 関数を使い、指定した桁数で丸めたいときは round 関数を使う。

<details><summary>答えと解説</summary>

**答え:** floor

floor() は引数を超えない最大の整数（切り捨て）を返します。

</details>

### 問3（通し #12）【選択】

`round(9.8765, 3, PHP_ROUND_HALF_EVEN)` の結果として正しいものはどれか？

- A. 9.876
- B. 9.877
- C. 9.88
- D. 10

<details><summary>答えと解説</summary>

**答え:** A. 9.876

PHP_ROUND_HALF_EVEN（偶数丸め）では、小数第4位が5のとき、小数第3位が偶数になる方向（6）へ丸められます。

</details>

### 問4（通し #13）【記述】

10以上15以下のランダムな整数を生成するPHPの関数呼び出しを記述せよ。

<details><summary>答えと解説</summary>

**答え:** rand(10, 15)

rand(min, max) は min 以上 max 以下の整数乱数を返します。

</details>

## 12-4. 配列関数（第7回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/12-04-array-functions.md) ｜ [📄 テキスト](../../text/lamp-basics/12-04-array-functions.md)

### 問1（通し #14）【選択】

`$arr = [10, "hello", [1, 2, 3]]; echo count($arr, COUNT_RECURSIVE);` の出力結果として正しいものはどれか？

- A. 6
- B. 3
- C. 5
- D. 4

<details><summary>答えと解説</summary>

**答え:** A. 6

外側の配列の3要素（10, "hello", 内側配列）に加え、内側配列の3要素（1, 2, 3）も再帰的にカウントされるため合計6になります。

</details>

### 問2（通し #15）【穴埋め】

配列を昇順にソートするには sort 関数を使い、降順（逆順）にソートするには [ ____ ] 関数を使う。

<details><summary>答えと解説</summary>

**答え:** rsort

rsort() は配列の要素を降順に並び替えます。

</details>

### 問3（通し #16）【選択】

`array_unique(["apple", "banana", "apple", "orange", "banana"])` の結果として正しいものはどれか？

- A. [0 => "apple", 1 => "banana", 3 => "orange"]
- B. [0 => "apple", 1 => "banana", 2 => "orange"]
- C. ["orange"]
- D. TRUE

<details><summary>答えと解説</summary>

**答え:** A. [0 => "apple", 1 => "banana", 3 => "orange"]

array_unique() は重複を削除した新しい配列を返しますが、元のキーは振り直されず初めの要素のキー（orangeは3）が保持されます。

</details>

### 問4（通し #17）【記述】

配列 `$arr` の中から値 `"日本"` を検索してそのキーを取得する関数名を答えよ。

<details><summary>答えと解説</summary>

**答え:** array_search

array_search(needle, haystack) は指定した値を配列から検索し、対応する最初のキーを返します。

</details>

## 12-5. 日付・時刻関数（第7回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/12-05-date-time-functions.md) ｜ [📄 テキスト](../../text/lamp-basics/12-05-date-time-functions.md)

### 問1（通し #18）【選択】

Unixタイムスタンプの基準となる日時として正しいものはどれか？

- A. 1970年1月1日 0時0分0秒
- B. 2000年1月1日 0時0分0秒
- C. 1900年1月1日 0時0分0秒
- D. 1980年1月1日 0時0分0秒

<details><summary>答えと解説</summary>

**答え:** A. 1970年1月1日 0時0分0秒

Unixタイムスタンプ（Unix Epoch）は1970年1月1日 0時0分0秒からの経過秒数です。

</details>

### 問2（通し #19）【穴埋め】

date() で「2020/02/14 09:43:11」のようにゼロ埋め2桁で年月日・24時間表記の時分秒を出力するフォーマット文字列は `"Y/m/d [ ____ ]:i:s"` である。

<details><summary>答えと解説</summary>

**答え:** H

大文字の H は24時間単位で先頭にゼロをつける（00〜23）フォーマット文字です。

</details>

### 問3（通し #20）【選択】

`mktime(0, 0, 0, 3, 0, 2020)` が表す日付として正しいものはどれか？

- A. 2020年2月29日
- B. 2020年3月1日
- C. 2020年2月28日
- D. エラーになる

<details><summary>答えと解説</summary>

**答え:** A. 2020年2月29日

mktime() の日（day）に0を指定すると前月の最終日になります。2020年は閏年のため2月29日になります。

</details>

### 問4（通し #21）【記述】

英文形式の文字列 `"+5 day"` をUnixタイムスタンプに変換するPHPの関数名を答えよ。

<details><summary>答えと解説</summary>

**答え:** strtotime

strtotime("+5 day") のように英文形式の日付・相対表現をタイムスタンプに変換できます。

</details>

## 12-6. ユーザー定義関数（第7回）

> 復習リンク: [📘 単元勉強ノート](../../notes/lamp-basics/12-06-user-defined-functions.md) ｜ [📄 テキスト](../../text/lamp-basics/12-06-user-defined-functions.md)

### 問1（通し #22）【穴埋め】

PHPでユーザー定義関数を宣言するキーワードは [ ____ ] であり、呼び出し元へ値を返すには return を使う。

<details><summary>答えと解説</summary>

**答え:** function

`function 関数名($引数) { ... }` の形式で独自の関数を定義します。

</details>

### 問2（通し #23）【選択】

PHPにおける変数のスコープ（有効範囲）の説明として正しいものはどれか？

- A. 関数の外で定義した変数に、関数の中からそのままアクセスすることはできない
- B. 関数の外で定義した変数は、どの関数の中からでも自由にアクセスできる
- C. 関数の中で定義した変数は、別の関数の中からも自由にアクセスできる
- D. 関数の中で定義した変数は、関数を呼び出した後なら関数の外からアクセスできる

<details><summary>答えと解説</summary>

**答え:** A. 関数の外で定義した変数に、関数の中からそのままアクセスすることはできない

PHPでは関数内の変数と関数外の変数のスコープが明確に分かれており、互いに直接アクセスすることはできません。

</details>

### 問3（通し #24）【記述】

2つの引数 `$x`, `$y` を受け取り、その合計を戻り値として返す関数 `calc` をPHPで定義せよ。

<details><summary>答えと解説</summary>

**答え:** function calc($x, $y) { return $x + $y; }

`function` で関数名と引数を定義し、`return` で計算結果を返します。

</details>
