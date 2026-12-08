# 📘 LAMP講座 基礎 / 12-8. ファイルシステム関数 勉強ノート

> [📄 完全テキスト](../../text/lamp-basics/12-08-filesystem-functions.md) ｜ [📝 確認問題](../../quiz/lamp-basics-quiz.md) ｜ [第8回まとめ](../by-lesson/lesson-08.md)

## ✅ 学習成果チェックリスト（シラバス）

- [ ] データベースへの接続とSQLの実行
- [ ] CSVファイル入出力の実行
- [ ] XSS対策

## 📌 単元要約

PHPでテキストファイルやCSVファイルを読み書きするためのファイルシステム関数（fopen, fclose, fgets, fwrite, fgetcsv, fputcsv）を学ぶ単元です。fopen のオープンモード（r / w / a 等）の違い、1行ずつの読み込み・上書き/追記書き込み、CSVの配列変換に加え、日本語CSV読み込み時の「5C問題」と setlocale による対処法まで確認します。

## 📝 要点サマリー

- Linux環境でPHPからファイルを書き込むには、対象フォルダに書き込み権限（`chmod a+w` 等）が必要
- ファイル操作の基本フローは「fopen で開く → fgets / fwrite 等で読み書き → fclose で閉じる」
- fopen のモードは `r`（読み込み専用・ファイル無ければエラー）、`w`（上書き・中身リセット）、`a`（末尾追記・リセットなし）が基本
- fgets() はファイルから1行ずつ読み込み、終端に達すると FALSE を返すため while ループで全行処理できる
- fgetcsv() はCSVを1行読み込んで配列に分割し、fputcsv() は配列をCSV形式の1行として書き込む
- 日本語CSVの読み込みでは「5C問題」（特定の漢字が直後のカンマをエスケープしてしまう現象）が起きることがあり、setlocale() 等で対策する

## 💻 重要コマンド・コード例

**ページ2（12. 8. ファイルシステム関数）**

```
[root@localhost ~]# chmod a+w /var/www/html/sample
```

**ページ3（12. 8. ファイルシステム関数）**

```
fopen( filename, mode [, use_include_path ] )
```

**ページ5（12. 8. ファイルシステム関数）**

```
fclose( handle )
```

**ページ6（12. 8. ファイルシステム関数）**

```
fgets( handle [, length ] )
```

**ページ7（12. 8. ファイルシステム関数）**

```
<?php
// ファイルを開く(読み取りモード)
$file = fopen("file.txt", "r");

// ファイルの中身を1行ずつ読み取る
while ($line = fgets($file)) {
    echo $line."<br>\n";
}

// ファイルを閉じる
fclose($file);
?>
```

**ページ8（12. 8. ファイルシステム関数）**

```
fwrite( handle, string [, length ] )
```

**ページ9（12. 8. ファイルシステム関数）**

```
<?php
// ファイルを開く(書き込みモード)
$file = fopen("write.txt", "w");

// ファイルに書き込む
fwrite($file, "書き込みモード");

// ファイルを閉じる
fclose($file);
?>
```

**ページ9（12. 8. ファイルシステム関数）**

```
<?php
// ファイルを開く(追加書き込みモード)
$file = fopen("append.txt", "a");

// ファイルに書き込む
fwrite($file, "1行追加\n");

// ファイルを閉じる
fclose($file);
?>
```

**ページ10（12. 8. ファイルシステム関数）**

```
fgetcsv( handle [, length [, delimiter [, enclosure [, escape ] ] ] ])
```

**ページ11（12. 8. ファイルシステム関数）**

```
<?php
// ファイルを開く(読み取りモード)
$file = fopen("sample.csv", "r");

// CSVファイルの中身を1行ずつ読み取る
while ($data = fgetcsv($file)) {
    echo " No.:".$data[0];
    echo " 名前:".$data[1];
    echo " 年齢:".$data[2];
    echo " 住所:".$data[3];
    echo "<hr>";
}
// ファイルを閉じる
fclose($file);
?>
```

**ページ13（12. 8. ファイルシステム関数）**

```
<?php
// ロケールを設定。
setlocale(LC_ALL, 'ja_Jp.UTF-8');

// ファイルを開く(読み取りモード)
$file = fopen("nihongo.csv", "r");

// CSVファイルの中身を1行ずつ読み取る
while ($data = fgetcsv($file)) {
    echo " No.:".$data[0];
    echo " 名前:".$data[1];
    echo " 年齢:".$data[2];
    echo " 住所:".$data[3];
    echo "<hr>";
}

// ファイルを閉じる
fclose($file);
?>
```

**ページ14（12. 8. ファイルシステム関数）**

```
fputcsv( handle, fields [, delimiter [, enclosure [, escape_char ] ] ] )
```

**ページ15（12. 8. ファイルシステム関数）**

```
<?php
// ファイルを開く(書き込みモード)
$file = fopen("export.csv", "w");

// 元の配列(2次元)
$arr = [
    [1, "りんご", 100],
    [2, "バナナ", 150],
    [3, "みかん", 200]
];

// 配列を1つずつファイルに書き込む
foreach ($arr as $data) {
    fputcsv($file, $data);
}

// ファイルを閉じる
fclose($file);
?>
```

## 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| fopen() | 指定したファイル名とモード（r, w, a など）でファイルを開き、ファイルポインタリソースを返す関数。 |
| fclose() | fopen() 等で開いたファイルを閉じる関数。 |
| fgets() | 開いたファイルから1行ずつ文字列を読み込む関数。終端に達すると FALSE を返す。 |
| fwrite() | 開いたファイルへ文字列を書き込む関数。書き込んだバイト数（失敗時は FALSE）を返す。 |
| fgetcsv() | CSVファイルから1行を読み込み、区切り文字（デフォルトはカンマ）で分割した配列を返す関数。 |
| fputcsv() | 配列をCSV形式にフォーマットしてファイルに1行書き込む関数。 |
| 5C問題 | 文字コード環境により「村」などの日本語文字が直後の文字をエスケープしてしまい、CSVの区切りがズレる問題。 |

## ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
