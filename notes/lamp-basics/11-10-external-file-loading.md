# 📘 LAMP講座 基礎 / 11-10. 外部ファイルの読み込み 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/11-10-external-file-loading.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第5回まとめ](../by-lesson/lesson-05.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] PHPにおける制御構文の書式理解
- [ ] $_GET, $_POSTの使用方法

## 📌 単元要約

定数や関数定義など共通コードを別ファイルに分離して再利用するための外部ファイル読み込み文（require / require_once / include / include_once）の役割と、読み込み失敗時の挙動の違い（Fatal Errorで停止 vs Warningで続行）および重複読み込み防止の意義を学びます。

## 📝 要点サマリー

- 外部ファイル読み込みには require、require_once、include、include_once の4種類がある。
- 読み込んだファイルは評価（実行）され、HTMLなら出力、PHPスクリプトなら実行される。
- require は読み込み失敗時に Fatal Error となり処理が停止する。
- include は読み込み失敗時に Warning を出力するが、処理はそのまま続行される。
- require_once / include_once は同じファイルを1回だけ読み込み、関数の再定義エラーや変数の再代入を防ぐ。

## 💻 重要コマンド・コード例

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

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| require | 指定した外部ファイルを読み込み実行する文。読み込み失敗時は Fatal Error で処理が停止する。 |
| include | 指定した外部ファイルを読み込み実行する文。読み込み失敗時は Warning を出力し処理は続行する。 |
| require_once | すでに読み込まれていない場合のみ1回だけ require する文。関数の再定義エラーなどを防ぐ。 |
| include_once | すでに読み込まれていない場合のみ1回だけ include する文。 |
| Fatal Error / Warning | Fatal Error は処理を即座に停止する致命的エラー、Warning は警告を出しつつ処理を続行するエラーレベル。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
