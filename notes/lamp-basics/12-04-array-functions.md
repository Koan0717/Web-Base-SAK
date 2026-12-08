# 📘 LAMP講座 基礎 / 12-4. 配列関数 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/12-04-array-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第7回まとめ](../by-lesson/lesson-07.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] substr関数の利用方法
- [ ] implode, explode関数の利用方法
- [ ] date関数の基本的な利用方法
- [ ] ユーザ定義関数の定義と実行

## 📌 単元要約

PHPの配列を操作する代表的な関数（array_sum, array_search, count, sort, rsort, array_unique, shuffle）を学ぶ単元です。配列要素の合計計算、値によるキー検索、要素数カウント（再帰モード含む）、昇順・降順ソート、重複削除、シャッフルの構文と動作をサンプルコードで確認します。

## 📝 要点サマリー

- array_sum() は配列内の数値の合計を int または float で返す
- array_search() は配列から指定した値を検索し、最初に見つかったキーを返す（見つからない場合は FALSE）
- count() は配列の要素数を返し、第2引数に COUNT_RECURSIVE を指定すると多次元配列も再帰的にカウントする
- sort() は配列を昇順に、rsort() は降順に並び替える（元の配列を直接変更し bool を返す）
- array_unique() は配列から重複する値を削除した新しい配列を返し、初めの要素のキーを保持する
- shuffle() は配列の要素をランダムに並び替える（元の配列を直接変更し bool を返す）

## 💻 重要コマンド・コード例

**ページ2（12. 4. 配列関数）**

```
array_sum( array )
```

**ページ2（12. 4. 配列関数）**

```
<?php
$arr = [1, 2, 3, 4, 5];
echo array_sum($arr);
?>
```

**ページ3（12. 4. 配列関数）**

```
array_search( needle, haystack, [ strict ] )
```

**ページ4（12. 4. 配列関数）**

```
<?php
$arr = ["jp" => "日本", "us" => "アメリカ", "br" => "ブラジル"];

$code = array_search("日本", $arr);

if ($code != false) {
    echo "日本のコードは $code です。";
} else {
    echo "日本のコードが見つかりません。";
}
?>
```

**ページ5（12. 4. 配列関数）**

```
count( array, [ mode ] )
```

**ページ6（12. 4. 配列関数）**

```
sort( array, [ sort_flags ] )
```

**ページ7（12. 4. 配列関数）**

```
<?php
$arr = [ 10, "hello", [1, 2, 3]];
// 通常モード
echo count($arr);
echo "<hr>";

// 再帰モード
echo count($arr, COUNT_RECURSIVE);
?>
```

**ページ7（12. 4. 配列関数）**

```
<?php
$arr = [40, 10, 30, 20, 50];
// 昇順でソート
sort($arr);
print_r($arr);
echo "<hr>";

// 降順でソート
rsort($arr);
print_r($arr);
?>
```

**ページ8（12. 4. 配列関数）**

```
array_unique( array, [ sort_flags ] )
```

**ページ9（12. 4. 配列関数）**

```
shuffle( array )
```

**ページ10（12. 4. 配列関数）**

```
<?php
$arr = ["apple", "banana", "apple",
"orange", "banana"];

$arr = array_unique($arr);
print_r($arr);
?>
```

**ページ10（12. 4. 配列関数）**

```
<?php
$arr = [1,2,3,4,5];
shuffle($arr);
print_r($arr);
?>
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| array_sum() | 配列の中の値の合計を計算して返す関数。 |
| array_search() | 指定した値を配列から検索し、見つかった場合は対応する最初のキー、見つからない場合は FALSE を返す関数。 |
| count() | 配列の要素数を数える関数。COUNT_RECURSIVE を指定すると再帰的にカウントする。 |
| sort() | 配列の中身を昇順にソートする関数。成功時 TRUE、失敗時 FALSE を返す。 |
| rsort() | 配列の中身を降順（逆順）にソートする関数。 |
| array_unique() | 配列から重複する値を削除して、新規の配列を返す関数。初めの要素のキーが保持される。 |
| shuffle() | 配列の要素の順序をランダムにシャッフルする関数。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
