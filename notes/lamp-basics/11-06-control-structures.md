# 📘 LAMP講座 基礎 / 11-6. 制御構造 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/11-06-control-structures.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第5回まとめ](../by-lesson/lesson-05.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] PHPにおける制御構文の書式理解
- [ ] $_GET, $_POSTの使用方法

## 📌 単元要約

PHPのプログラムの流れを制御する分岐処理（if / if-else / elseif / switch）、反復処理（for / while / do..while / foreach）、および処理の脱出命令（exit / return / break / continue）の構文と動作の違いをサンプルコードとともに学びます。

## 📝 要点サマリー

- 条件分岐には if / if-else / elseif を用い、1つの変数の値による多重判定には switch 文を使う。
- switch 文の各 case の末尾に break; を書き忘れると、後続の case や default も連続実行される。
- for 文は決められた回数の繰り返しに適し、while 文は条件が true の間繰り返す（増減忘れで無限ループに注意）。
- do..while 文はループの最後で条件を判定するため、最低1回の実行が保証される。
- foreach 文は配列（$arr as $val）や連想配列（$arr as $key => $val）の全要素を順に処理できる。
- exit は PHP 全体の処理を終了し、return は関数処理を終了する。
- break は最も近いループを中断して抜け、continue はその回の残りをスキップして次のループへ進む。

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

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

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
