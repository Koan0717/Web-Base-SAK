# 📘 LAMP講座 基礎 / 12-3. 数値関数 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/12-03-numeric-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第7回まとめ](../by-lesson/lesson-07.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] substr関数の利用方法
- [ ] implode, explode関数の利用方法
- [ ] date関数の基本的な利用方法
- [ ] ユーザ定義関数の定義と実行

## 📌 単元要約

PHPの数値処理に関する基本関数（is_numeric, floor, round, max, min, rand）を学ぶ単元です。数値判定、小数の切り捨てや四捨五入・偶数丸め、配列や複数値からの最大値・最小値取得、指定範囲での乱数生成の構文と使い方をサンプルコードで確認します。

## 📝 要点サマリー

- is_numeric() は変数が数値または数値形式の文字列（例: "100"）であるかを判定し bool を返す
- floor() は小数の端数を切り捨て、元の値を超えない最大の整数を float 型で返す
- round() は浮動小数点数を指定桁数（デフォルト0）で丸め、第3引数で偶数丸め（PHP_ROUND_HALF_EVEN）などのモードを指定できる
- max()・min() は配列または複数の引数の中から最大値・最小値を返す
- rand(min, max) は min 以上 max 以下のランダムな整数を返す（引数省略時は 0 〜 getrandmax()）

## 💻 重要コマンド・コード例

**ページ2（12. 3. 数値関数）**

```
is_numeric( var )
```

**ページ3（12. 3. 数値関数）**

```
<?php
$var = 100;

if (is_numeric($var)) {
    echo '$varは数値です';
} else {
    echo '$varは数値ではありません。';
}
?>
```

**ページ4（12. 3. 数値関数）**

```
floor( value )
```

**ページ5（12. 3. 数値関数）**

```
round( val, [ precision, [ mode ] ] )
```

**ページ6（12. 3. 数値関数）**

```
<?php
// floorの例
$val = 9.8765;
echo floor($val);
echo "<hr>";

// roundの例1
echo round($val);
echo "<hr>";

// roundの例2
echo round($val, 3);
echo "<hr>";

// roundの例3(偶数丸め)
echo round($val, 3, PHP_ROUND_HALF_EVEN);
?>
```

**ページ7（12. 3. 数値関数）**

```
max( values )
max( value1, [ value2, [ value3, ... ] ])
```

**ページ8（12. 3. 数値関数）**

```
min( values )
min( value1, [ value2, [ value3, ... ] ])
```

**ページ9（12. 3. 数値関数）**

```
<?php
$values = [80, 50, 70, 90, 60];

echo "valuesの最大は".max($values);
echo " 最小は".min($values);
echo "<hr>";

$a = 100;
$b = 300;
$c = 200;

echo "abcの最大は".max($a, $b, $c);
echo " 最小は".min($a, $b, $c);
?>
```

**ページ10（12. 3. 数値関数）**

```
rand()
rand( min, max )
```

**ページ11（12. 3. 数値関数）**

```
<?php
// 引数無し
echo rand();
echo "<hr>";

// 引数有り
echo rand(10, 15);
echo "<hr>";

// 例
$val = rand(1, 3);
switch ($val) {
    case 1:
        echo "大当たり";
        break;
    case 2:
        echo "当たり";
        break;
    case 3:
        echo "はずれ";
        break;
}
?>
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| is_numeric() | 変数が数値または数値形式の文字列かどうかを判定し、TRUE / FALSE を返す関数。 |
| floor() | 小数の端数を切り捨て、引数以下の最大の整数を float 型で返す関数。 |
| round() | 浮動小数点数を指定の桁数・丸めモードで丸めた値を返す関数。 |
| PHP_ROUND_HALF_EVEN | round() の第3引数に指定する定数で、端数がちょうど0.5のときに最も近い偶数へ丸める（偶数丸め）。 |
| max() | 配列または複数の引数の中から最大の値を返す関数。 |
| min() | 配列または複数の引数の中から最小の値を返す関数。 |
| rand() | 指定した最小値（min）以上、最大値（max）以下の整数乱数を生成する関数。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
