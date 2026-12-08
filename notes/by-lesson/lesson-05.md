# 📗 第5回：[LAMP基礎] PHP Programing 1 まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第5回 確認問題](../../quiz/by-lesson/lesson-05-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] PHPにおける制御構文の書式理解
- [ ] $_GET, $_POSTの使用方法

## 📘 LAMP講座 基礎 / 11-6. 制御構造

> [📄 完全テキスト](../../text/lamp-basics/11-06-control-structures.md) ｜ [📘 単元別ノート](../lamp-basics/11-06-control-structures.md)

### 📌 単元要約

PHPのプログラムの流れを制御する分岐処理（if / if-else / elseif / switch）、反復処理（for / while / do..while / foreach）、および処理の脱出命令（exit / return / break / continue）の構文と動作の違いをサンプルコードとともに学びます。

### 📝 要点サマリー

- 条件分岐には if / if-else / elseif を用い、1つの変数の値による多重判定には switch 文を使う。
- switch 文の各 case の末尾に break; を書き忘れると、後続の case や default も連続実行される。
- for 文は決められた回数の繰り返しに適し、while 文は条件が true の間繰り返す（増減忘れで無限ループに注意）。
- do..while 文はループの最後で条件を判定するため、最低1回の実行が保証される。
- foreach 文は配列（$arr as $val）や連想配列（$arr as $key => $val）の全要素を順に処理できる。
- exit は PHP 全体の処理を終了し、return は関数処理を終了する。
- break は最も近いループを中断して抜け、continue はその回の残りをスキップして次のループへ進む。

### 💻 重要コマンド・コード例

**ページ2（11.6. 制御構造 - 分岐処理（if文））**

```
<?php
// Sample19.php
$a = 10;
if ($a > 5) {
    echo "5より大きい";
}
?>
```

**ページ3（11.6. 制御構造 - 分岐処理（if-else文））**

```
<?php
// Sample20.php
$a = 10;
if ($a > 15) {
    echo "15より大きい";
} else {
    echo "15以下です";
}
?>
```

**ページ4（11.6. 制御構造 - 分岐処理（elseif文））**

```
<?php
// Sample21.php
$a = 7;
if ($a > 10) {
    echo "10より大きいです";
}elseif($a > 5){
    echo "5より大きいです";
}else{
    echo "5以下です";
}
?>
```

**ページ5（11.6. 制御構造 - 多重判定処理（switch文））**

```
switch (式) {
  case 値A :
    式の値が値Aと一致している時の処理
    break;
  case 値B :
    式の値が値Bと一致している時の処理
    break;
  default :
    式の値がいずれの値とも一致しない時の処理
}
```

**ページ6（11.6. 制御構造 - switch文（サンプルとbreakの役割））**

```
<?php
// Sample22.php
$a = 2;
switch($a){
    case 1:
        echo "1番目";
        break;
    case 2:
        echo "2番目";
        break;
    case 3:
        echo "3番目";
        break;
    default:
        echo "それ以外";
}
?>
```

**ページ7（11.6. 制御構造 - 反復処理（for文））**

```
<?php
// Sample23.php
for ($i = 1; $i <= 10; $i++) {
    echo "{$i}<br>\n";
}
?>
```

**ページ8（11.6. 制御構造 - 反復処理（while文））**

```
<?php
// Sample24.php
$i = 0;
while ($i <= 10) {
    print $i;
    $i++;
}
?>
```

**ページ9（11.6. 制御構造 - 反復処理（do..while文））**

```
<?php
// Sample25.php
$i = 0;
do {
    echo "カウント:{$i}<br>\n";
    $i++;
} while ($i < 5);
?>
```

**ページ10（11.6. 制御構造 - 反復処理（foreach文・配列））**

```
<?php
// Sample26.php
$fruits = ["りんご","バナナ","メロン","ぶどう","もも"];
foreach($fruits as $f){
    echo "{$f}<br>\n";
}
?>
```

**ページ11（11.6. 制御構造 - 反復処理（foreach文・連想配列））**

```
<?php
// Sample27.php
$arr = [
    "りんご" => "赤",
    "バナナ" => "黄",
    "メロン" => "緑",
    "ぶどう" => "紫"
];

foreach($arr as $name => $color){
    echo "{$name} : {$color}<br>\n";
}
?>
```

**ページ12（11.6. 制御構造 - 処理の脱出（exit命令・return命令））**

```
exit; // PHPの終了
```

**ページ12（11.6. 制御構造 - 処理の脱出（exit命令・return命令））**

```
return; // 関数終了
```

**ページ13（11.6. 制御構造 - 処理の脱出（break命令・continue文））**

```
break; // 反復終了
```

**ページ13（11.6. 制御構造 - 処理の脱出（break命令・continue文））**

```
continue; // 次の反復へスキップ
```

**ページ14（11.6. 制御構造 - exit の例）**

```
<?php
// Sample28.php
$arr = [100, 200, "xyz"];
$total = 0;
foreach ($arr as $a) {
    if (is_numeric($a)) {
        $total += $a;
    } else {
        echo "数字以外の値が含まれています。";
        exit;
    }
}

echo "合計:{$total}";
?>
```

**ページ15（11.6. 制御構造 - break の例）**

```
<?php
// Sample29.php
$arr = [100, 200, "xyz", 400];
$total = 0;
foreach ($arr as $a) {
    if (is_numeric($a)) {
        $total += $a;
    } else {
        echo "処理を中断します<br>\n";
        break;
    }
}

echo "合計:{$total}";
?>
```

**ページ16（11.6. 制御構造 - continue の例）**

```
<?php
// Sample30.php
$arr = [100, 200, "xyz", 400];
$total = 0;
foreach ($arr as $a) {
    if (is_numeric($a)) {
        $total += $a;
    } else {
        echo "処理をスキップします<br>\n";
        continue;
    }
}

echo "合計:{$total}";
?>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| if / elseif / else | 条件式の真偽によって処理を分岐させる基本制御構文。 |
| switch / case / default | 1つの式の値と一致する case に分岐する多重判定構文。各 case の末尾に break; を書く。 |
| for文 | 初期値・条件式・増減式を指定して、決められた回数だけ処理を繰り返す構文。 |
| while文 | 条件式が true の間、処理を繰り返す前判定ループ構文。 |
| do..while文 | 処理を先に実行してから末尾で条件判定を行う後判定ループ構文。最低1回は実行される。 |
| foreach文 | 配列や連想配列の要素を先頭から1つずつ取り出して処理する反復構文。 |
| exit | PHPスクリプト（<?php ～ ?>）全体の実行を即座に終了する命令。 |
| return | 現在の関数処理を終了して呼び出し元に戻る命令。 |
| break | 最も近いループ（for/while/foreach）や switch 文を無条件に中断して抜ける命令。 |
| continue | 現在のループ回の残りの処理をスキップし、次の繰り返し回へ進む命令。 |
| is_numeric() | 値が数値または数値形式の文字列かどうかを判定する関数。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 11-7. その他の演算子

> [📄 完全テキスト](../../text/lamp-basics/11-07-other-operators.md) ｜ [📘 単元別ノート](../lamp-basics/11-07-other-operators.md)

### 📌 単元要約

PHPの特殊な演算子として、条件に応じて値を返す3項演算子（? :）、エラー出力を抑制するエラー制御演算子（@）、シェルコマンドを実行する実行演算子（バッククォート）、および配列同士の結合や比較を行う配列演算子（+, ==, === など）の動作を学びます。

### 📝 要点サマリー

- 3項演算子「(条件式) ? (式1) : (式2)」は、条件がTRUEなら式1、FALSEなら式2を返す。
- エラー制御演算子「@」を式の前に付けると、その式で発生するエラー出力を抑制できる（ifや関数定義の前には付けられない）。
- 実行演算子（バッククォート `コマンド`）はシェルコマンドを実行し、shell_exec関数と等価である。
- 配列の比較において「==」はキー/値のペアが同じならTRUE、「===」は並び順とデータ型まで一致しないとTRUEにならない。
- 配列の結合演算子「+」で同じキーが重複した場合、左辺の配列の値が優先して残る。

### 💻 重要コマンド・コード例

**ページ2（11.7. その他の演算子 - 3項演算子）**

```
<?php
// Sample31.php
$num = 10;
echo $num > 5 ? "5より大きい" : "5以下";
?>
```

**ページ3（11.7. その他の演算子 - エラー制御演算子）**

```
<?php
// Sample32.php
$my_file = @file('non_existent_file');
$value = @$_GET["key"];
?>
```

**ページ4（11.7. その他の演算子 - 実行演算子）**

```
<?php
// Sample33.php (Windowsの場合)
$list=`dir /b`;
var_dump($list);
?>
```

**ページ4（11.7. その他の演算子 - 実行演算子）**

```
$list=`ls`;
```

**ページ6（11.7. その他の演算子 - 配列演算子（比較演算子の例））**

```
<?php
// Sample34.php
$a = ["a"=>"みかん", "b"=>"りんご"];
$b = ["b"=>"りんご", "a"=>"みかん"];

var_dump($a == $b);
echo "<hr>";
var_dump($a === $b);
?>
```

**ページ7（11.7. その他の演算子 - 配列演算子（結合演算子の例））**

```
<?php
// Sample35.php
$a = ["a"=>"apple", "b"=>"banana"];
$b = ["a"=>"orange", "b"=>"strawberry", "c"=>"cherry"];

$c = $a + $b;
print_r($c);

echo "<hr>";

$c = $b + $a;
print_r($c);
?>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 3項演算子 (? :) | 条件式がTRUEなら式1、FALSEなら式2を返す簡潔な条件分岐演算子。 |
| エラー制御演算子 (@) | 式の先頭に付けることで、その式から発生するエラーメッセージの出力を抑制する演算子。 |
| 実行演算子 (` `) | バッククォートで囲んだ文字列をOSのシェルコマンドとして実行する演算子。shell_exec() と等価。 |
| 配列結合演算子 (+) | 2つの配列を結合する演算子。キーが重複した場合は左辺の要素が優先される。 |
| 配列の同一比較 (===) | 2つの配列のキー/値のペアだけでなく、要素の並び順とデータ型まですべて一致するときに TRUE を返す比較。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 11-8. 定義済み変数とGET・POST

> [📄 完全テキスト](../../text/lamp-basics/11-08-predefined-variables-get-post.md) ｜ [📘 単元別ノート](../lamp-basics/11-08-predefined-variables-get-post.md)

### 📌 単元要約

PHPがあらかじめ用意している定義済み変数（$_GET、$_POST、$_COOKIE、$_FILES、$_SESSION、$_SERVERなど）の役割と、HTMLフォームからGET・POSTリクエストで送信されたデータを連想配列として受け取る方法、チェックボックスによる配列送信とisset()による存在確認、開発者ツールでのリクエスト確認手順を学びます。

### 📝 要点サマリー

- PHPには $_GET、$_POST、$_COOKIE、$_FILES、$_SESSION、$_SERVER などの定義済み変数が用意されている。
- $_GET と $_POST には、フォームから送信されたデータが連想配列として格納される。
- GETリクエストはURL末尾に「?パラメータ1=値1&パラメータ2=値2」が付与されるが、POSTリクエストはURLに付かない。
- チェックボックスなどで複数値を配列として送信するには、HTMLの name 属性を「fruits[]」のように指定する。
- isset() 関数を使うと、変数がセットされているか（NULLでないか）を安全に調べられる。
- Chrome開発者ツール（F12）のNetwork→Headersタブで、POSTはForm Data、GETはQuery String Parametersを確認できる。

### 💻 重要コマンド・コード例

**ページ3（11.8. 定義済み変数と GET・POST - $_GETの例（コード））**

```
<!-- Form_Get.html -->
<html>
<header>
  <meta charset="UTF-8">
</header>
<body>
  <form method="GET" action="Sample31.php">
    num1:<input type="text" name="num1"><br>
    num2:<input type="text" name="num2"><br>
    <input type="submit">
  </form>
</body>
</html>
```

**ページ3（11.8. 定義済み変数と GET・POST - $_GETの例（コード））**

```
<?php
// Sample36.php
echo "num1 => ".$_GET["num1"]."<br>\n";
echo "num2 => ".$_GET["num2"]."<br>\n";
?>
```

**ページ5（11.8. 定義済み変数と GET・POST - $_POSTの例（コード））**

```
<!-- Form_Post.html -->
<html>
<header>
  <meta charset="UTF-8">
</header>
<body>
  <form method="POST" action="Sample32.php">
    num1:<input type="text" name="num1"><br>
    num2:<input type="text" name="num2"><br>
    <input type="submit">
  </form>
</body>
</html>
```

**ページ5（11.8. 定義済み変数と GET・POST - $_POSTの例（コード））**

```
<?php
// Sample37.php
echo "num1 => ".$_POST["num1"]."<br>\n";
echo "num2 => ".$_POST["num2"]."<br>\n";
?>
```

**ページ7（11.8. 定義済み変数と GET・POST - フォームから配列を送信する例）**

```
<!-- Form_Checkbox.html -->
<html>
<header>
  <meta charset="UTF-8">
</header>
<body>
  <form method="GET" action="Sample33.php">
    りんご:<input type="checkbox" name="fruits[]" value="apple"><br>
    バナナ:<input type="checkbox" name="fruits[]" value="banana"><br>
    みかん:<input type="checkbox" name="fruits[]" value="orange"><br>
    <input type="submit">
  </form>
</body>
</html>
```

**ページ7（11.8. 定義済み変数と GET・POST - フォームから配列を送信する例）**

```
<?php
// Sample38.php
if (isset($_GET["fruits"])) {
    var_dump($_GET["fruits"]);
}
?>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| $_GET | GETリクエストで送信されたパラメータが連想配列として格納される定義済み変数。 |
| $_POST | POSTリクエストで送信されたデータが連想配列として格納される定義済み変数。 |
| $_FILES | POSTリクエストでアップロードされたファイルの情報が格納される定義済み変数。 |
| $_SESSION | 現在有効なセッション情報が格納される定義済み変数。 |
| $_COOKIE | クライアントから送信されたCOOKIE情報が格納される定義済み変数。 |
| $_SERVER | サーバの種類やリクエスト情報など、実行環境で設定された変数が格納される定義済み変数。 |
| isset() | 変数がセットされており、かつ NULL でないことを調べるPHP関数。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 11-9. 定数

> [📄 完全テキスト](../../text/lamp-basics/11-09-constants.md) ｜ [📘 単元別ノート](../lamp-basics/11-09-constants.md)

### 📌 単元要約

PHPで値を書き換えられない「定数」をdefine()関数で宣言・参照する方法（先頭に$を付けないルールや命名規則、配列の定数定義）と、PHPにあらかじめ用意されている定義済み定数（PHP_VERSION、E_ALLなど）および記述位置に応じて値が変わるマジック定数（__FILE__、__DIR__、__LINE__など）を学びます。

### 📝 要点サマリー

- 定数は一度定義すると値を書き換えられず、define("定数名", 値); で宣言する。
- 定数は宣言時も参照時も先頭に「$」を付けない。
- 定数名には英数字とアンダースコア「_」が使え、大文字と小文字が区別される。
- define() を使うと配列も定数として定義できる。
- PHP_OS、PHP_VERSION、E_ERROR、E_ALL などの定義済み定数は宣言なしで利用できる。
- マジック定数（__FILE__、__DIR__、__LINE__ など）は左右にアンダースコア2つを付け、記述場所に応じて値が変化し、大文字小文字を区別しない。

### 💻 重要コマンド・コード例

**ページ2（11.9. 定数 - PHPでの定数・定数名の命名規則）**

```
define("定数名","値");
```

**ページ3（11.9. 定数 - 定数の例）**

```
<?php
// Sample39.php
define("MIN_VALUE", 0.00);
define("MAX_VALUE", 99.99);

$num = 100;
if ($num < MIN_VALUE || $num > MAX_VALUE) {
    echo "有効な範囲外の値です";
}
?>
```

**ページ3（11.9. 定数 - 定数の例）**

```
<?php
// Sample40.php
define("PLANETS", ["水星","金星","地球","火星","木星","土星","天王星","海王星"]);

foreach (PLANETS as $name) {
    echo $name."<br>\n";
}
?>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| 定数 | 一度定義すると値を変更できない識別子。変数と違い先頭に「$」を付けない。 |
| define() | PHPで定数を宣言するための関数。構文は define("定数名", 値);。 |
| 定義済み定数 | PHPにあらかじめ用意されている定数（PHP_OS、PHP_VERSION、TRUE、FALSE、E_ALLなど）。 |
| マジック定数 | 記述されたファイル・行・関数など使われ方によって値が変化する特殊な定義済み定数。大文字小文字を区別しない。 |
| __FILE__ / __DIR__ / __LINE__ | 処理中のファイル名、そのファイルが存在するディレクトリ、処理中の行番号を表すマジック定数。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く

## 📘 LAMP講座 基礎 / 11-10. 外部ファイルの読み込み

> [📄 完全テキスト](../../text/lamp-basics/11-10-external-file-loading.md) ｜ [📘 単元別ノート](../lamp-basics/11-10-external-file-loading.md)

### 📌 単元要約

定数や関数定義など共通コードを別ファイルに分離して再利用するための外部ファイル読み込み文（require / require_once / include / include_once）の役割と、読み込み失敗時の挙動の違い（Fatal Errorで停止 vs Warningで続行）および重複読み込み防止の意義を学びます。

### 📝 要点サマリー

- 外部ファイル読み込みには require、require_once、include、include_once の4種類がある。
- 読み込んだファイルは評価（実行）され、HTMLなら出力、PHPスクリプトなら実行される。
- require は読み込み失敗時に Fatal Error となり処理が停止する。
- include は読み込み失敗時に Warning を出力するが、処理はそのまま続行される。
- require_once / include_once は同じファイルを1回だけ読み込み、関数の再定義エラーや変数の再代入を防ぐ。

### 💻 重要コマンド・コード例

**ページ4（11.10. 外部ファイルの読み込み - require文とinclude文の例）**

```
<?php
// file.php
    echo "読み込ませるファイル";
?>
```

**ページ4（11.10. 外部ファイルの読み込み - require文とinclude文の例）**

```
<?php
// Sample41.php
require("file.php");

echo "<hr>";
echo "読み込む側のファイル";
?>
```

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| require | 指定した外部ファイルを読み込み実行する文。読み込み失敗時は Fatal Error で処理が停止する。 |
| include | 指定した外部ファイルを読み込み実行する文。読み込み失敗時は Warning を出力し処理は続行する。 |
| require_once | すでに読み込まれていない場合のみ1回だけ require する文。関数の再定義エラーなどを防ぐ。 |
| include_once | すでに読み込まれていない場合のみ1回だけ include する文。 |
| Fatal Error / Warning | Fatal Error は処理を即座に停止する致命的エラー、Warning は警告を出しつつ処理を続行するエラーレベル。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
