# Webアプリケーション基礎 / 6. Webアプリケーション簡易サンプル

- **教科書**: Webアプリケーション基礎
- **シラバス区分**: Webアプリケーション講座 基礎
- **対応回次**: 第10回、第11回
- **ページ数**: 14 ページ
- **取得日時**: 2026-12-08T08:34:58.089Z
- **URL**: https://app.bookns.jp/
- **学習リンク**: [📘 単元勉強ノート](../../notes/web-app-basics/06-web-app-simple-sample.md) ｜ [📝 確認問題](../../quiz/web-app-basics-quiz.md)

## 📌 単元の概要

PHPとCSVファイルを使った2つの簡易Webアプリ（「TODOアプリ」と「社員名簿」）のコードを通じて、「入力→検証→処理→保存→リダイレクト→一覧表示」という基本サイクルを学ぶ単元です。fopen/fgetcsv/fputcsvによるファイル操作、htmlspecialcharsによるXSS対策、header('Location: ...')によるリダイレクト、およびファイル保存とRDBの比較を解説しています。

---

## 1-6. Webアプリケーション簡易サンプル

### ページ 1：Webアプリケーション簡易サンプル

06 Webアプリケーション簡易サンプル

この章で学ぶポイント:
- TODOサンプル
- 社員名簿サンプル
- コードの読み方（流れを掴む）
- 行番号付きで処理の順番を追う

### ページ 2：サンプルの要件と構成

- 開発言語: PHP
- 目的: データの「入力」・「一覧表示」・「保存」という、Webアプリケーションの基本的なデータの流れを把握する
- システム構成: クライアント → Apache → アプリ → 簡易データストア

ポイント: 詳細なコード記述よりも、「データがどう流れて保存されるか」の仕組みを理解しましょう。

### ページ 3：TODOアプリ：要件とフロー

- 機能：追加、一覧表示
- 画面：一覧（入力欄付き）
- データ：CSVファイルで保存

ポイント: 学習目的は“流れ”の理解。作り込みは最小でOK

### ページ 4：TODOアプリ：追加＋一覧（CSV読み込み部）

todo.php（1〜13行目）: CSVファイル（todo.csv）が存在すれば fopen('r') で開き、fgetcsv() で1行ずつ読み込んで $todos 配列に title と done フラグを格納し、fclose() で閉じる。

```
<?php
$file = 'todo.csv';
// CSVからTODOリストを読み込む
$todos = [];
if (file_exists($file)) {
  $fp = fopen($file, 'r');
  while (($row = fgetcsv($fp)) !== false) {
    if (count($row) >= 2) {
      $todos[] = ['title' => $row[0], 'done' => $row[1] === '1'];
    }
  }
  fclose($fp);
}
```

### ページ 5：TODOアプリ：追加＋一覧（POST処理・CSV書き込み部）

todo.php（14〜30行目）: POSTリクエスト時に $_POST['title'] を trim() で整形し、空でなければ $todos に追加する。その後 fopen('w') と fputcsv() で全件をCSVファイルに書き込み、header('Location: todo.php') と exit でリダイレクト（PRGパターン）する。

```
// POSTリクエスト処理
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
  $t = trim($_POST['title'] ?? '');
  if ($t !== '') {
    $todos[] = ['title' => $t, 'done' => false];
  }
  // CSVに書き込む
  $fp = fopen($file, 'w');
  foreach ($todos as $todo) {
    fputcsv($fp, [$todo['title'], $todo['done'] ? '1' : '0']);
  }
  fclose($fp);

  header('Location: todo.php');
  exit;
}
?>
```

### ページ 6：TODOアプリ：追加＋一覧（HTML出力部）

todo.php（31〜37行目）: POST送信フォームと、$todos を foreach でループして一覧表示するHTML部。出力時には htmlspecialchars() でエスケープ処理を行っている。

ポイント: ファイル保存でも「入力→処理→出力」の流れは同じ

```
<h1>TODO</h1>
<form method="post"><input name="title"><button>追加</button></form>
<ul>
  <?php foreach ($todos as $v): ?>
    <li><?= htmlspecialchars($v['title']) ?><?= $v['done'] ? '（完了）' : '' ?></li>
  <?php endforeach; ?>
</ul>
```

### ページ 7：社員名簿：画面フロー

[図解] 社員名簿の画面フロー: 一覧画面 (List) → 追加フォーム (Form) → 追加処理 (Process) → リダイレクト (Redirect)

入力項目 (Input):
- 氏名 (Name): 社員の名前を入力
- 部署 (Dept): 所属部署を入力
- メール (Email): 連絡先メールアドレス

バリデーション概要:
- 必須チェック: 全ての項目が入力されているか
- 形式チェック: メールアドレスの形式（@有無など）
- 長さチェック: 極端に長い文字列を制限

ポイント: 「一覧表示」と「データ追加」というWebアプリの最も基本的なサイクルを確認します。

### ページ 8：社員名簿：一覧表示（CSV読み込み部）

list.php（1〜12行目）: members.csv が存在すれば fopen('r') と fgetcsv() で読み込み、氏名（name）と部署（dept）を $data 配列へ格納する。

```
<?php
$data = [];
if (file_exists('members.csv')) {
  $fp = fopen('members.csv', 'r');
  while (($row = fgetcsv($fp)) !== false) {
    if (count($row) >= 2) {
      $data[] = ['name' => $row[0], 'dept' => $row[1]];
    }
  }
  fclose($fp);
}
?>
```

### ページ 9：社員名簿：一覧表示（HTML出力部）

list.php（13〜20行目）: $data を foreach で展開し、氏名と部署を htmlspecialchars() でエスケープしながらリスト表示する。

ポイント: 出力時は必ずエスケープ（XSS対策）を行う

```
<h1>社員一覧</h1>
<ul>
  <?php foreach ($data as $m): ?>
    <li>
      <?= htmlspecialchars($m['name']) ?> (<?= htmlspecialchars($m['dept']) ?>)
    </li>
  <?php endforeach; ?>
</ul>
```

### ページ 10：社員名簿：追加フォーム

form.html（1〜7行目）: UTF-8のmetaタグを指定し、action="process.php" method="post" で氏名（name）と部署（dept）を送信するフォーム。

ポイント: ファイルをUTF-8で保存する場合は、metaタグを入れる

```
<meta charset="utf-8">
<h1>追加</h1>
<form action="process.php" method="post">
  <input name="name">
  <input name="dept">
  <input type="submit" value="送信">
</form>
```

### ページ 11：社員名簿：追加処理

process.php（1〜15行目）: $_POST から name と dept を受け取って trim() し、どちらかが空なら form.html へリダイレクトする（必須チェック）。入力が揃っていれば members.csv を追記モード ('a') で開いて fputcsv() で1行追記し、list.php へリダイレクトする。

ポイント: 必須チェック → 保存 → リダイレクト の基本の流れ

```
<?php
$name = trim($_POST['name'] ?? '');
$dept = trim($_POST['dept'] ?? '');

if ($name === '' || $dept === '') {
  header('Location: form.html');
  exit;
}

$fp = fopen('members.csv', 'a');
fputcsv($fp, [$name, $dept]);
fclose($fp);

header('Location: list.php');
exit;
```

### ページ 12：データ保存の選択肢

データ保存方式の比較:
- ファイル (JSON/CSV) | メリット: 手軽に利用できる、特別な構築作業が不要 | デメリット: 同時更新に弱い（競合しやすい）、データ検索や集計が遅い
- RDB (MySQL等) | メリット: 同時性・検索・整合性に強い、複雑な条件での抽出が得意 | デメリット: DBサーバの構築・運用が必要、SQLの習得コストがかかる

学習段階に応じて選ぶ:
初学者はファイル保存で「流れ」を掴み、実務レベルではRDBを採用するのが一般的です。

### ページ 13：次に進むためのポイント

- PHP文法の基礎: 基本的な構文、関数、クラスなどの言語仕様を深く学ぶ
- HTML/CSSの強化: 見やすく使いやすいUIを作るためのフロントエンド技術
- セッション・バリデーションの実装演習: セキュリティとユーザビリティを意識した実践的な実装力

ポイント: “読める → 書ける → 設計できる”の順で伸ばす

### ページ 14：第6章 まとめ

- 社員名簿/TODOで「入力→処理→保存→表示」を体験
- 行番号で処理の順番を追うと理解が深まる
- 実務ではDBと安全対策を前提に発展させる

