# 6. Webアプリケーション簡易サンプル

- 書籍: Webアプリケーション基礎
- シラバス: Webアプリケーション講座 基礎（第10・11回）
- スライド数: 14枚

## 要約

PHPとCSVファイルを使った2つの簡易Webアプリ（「TODOアプリ」と「社員名簿」）のコードを通じて、「入力→検証→処理→保存→リダイレクト→一覧表示」という基本サイクルを学ぶ単元です。fopen/fgetcsv/fputcsvによるファイル操作、htmlspecialcharsによるXSS対策、header('Location: ...')によるリダイレクト、およびファイル保存とRDBの比較を解説しています。

## スライド一覧

### p.1 Webアプリケーション簡易サンプル

この章で学ぶポイント: TODOサンプル / 社員名簿サンプル / コードの読み方（流れを掴む） / 行番号付きで処理の順番を追う

### p.2 サンプルの要件と構成

- 開発言語: PHP
- 目的: データの「入力」・「一覧表示」・「保存」という基本的なデータの流れを把握する
- システム構成: クライアント → Apache → アプリ → 簡易データストア

### p.3 TODOアプリ：要件とフロー

- 機能: 追加、一覧表示
- 画面: 一覧（入力欄付き）
- データ: CSVファイルで保存

### p.4〜p.6 TODOアプリ：追加＋一覧 (`todo.php`)

```php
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
<h1>TODO</h1>
<form method="post"><input name="title"><button>追加</button></form>
<ul>
  <?php foreach ($todos as $v): ?>
    <li><?= htmlspecialchars($v['title']) ?><?= $v['done'] ? '（完了）' : '' ?></li>
  <?php endforeach; ?>
</ul>
```

- ポイント: ファイル保存でも「入力→処理→出力」の流れは同じ

### p.7 社員名簿：画面フロー

- 画面フロー: 一覧画面 (List) → 追加フォーム (Form) → 追加処理 (Process) → リダイレクト (Redirect)
- 入力項目: 氏名 (Name)、部署 (Dept)、メール (Email)
- バリデーション概要: 必須チェック、形式チェック（@有無など）、長さチェック

### p.8〜p.9 社員名簿：一覧表示 (`list.php`)

```php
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
<h1>社員一覧</h1>
<ul>
  <?php foreach ($data as $m): ?>
    <li>
      <?= htmlspecialchars($m['name']) ?> (<?= htmlspecialchars($m['dept']) ?>)
    </li>
  <?php endforeach; ?>
</ul>
```

- ポイント: 出力時は必ずエスケープ（XSS対策）を行う

### p.10 社員名簿：追加フォーム (`form.html`)

```html
<meta charset="utf-8">
<h1>追加</h1>
<form action="process.php" method="post">
  <input name="name">
  <input name="dept">
  <input type="submit" value="送信">
</form>
```

- ポイント: ファイルをUTF-8で保存する場合は、metaタグを入れる

### p.11 社員名簿：追加処理 (`process.php`)

```php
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

- ポイント: 必須チェック → 保存 → リダイレクト の基本の流れ

### p.12 データ保存の選択肢

| 種類 | メリット | デメリット |
|---|---|---|
| ファイル (JSON/CSV) | 手軽に利用できる、特別な構築作業が不要 | 同時更新に弱い（競合しやすい）、データ検索や集計が遅い |
| RDB (MySQL等) | 同時性・検索・整合性に強い、複雑な条件での抽出が得意 | DBサーバの構築・運用が必要、SQLの習得コストがかかる |

### p.13 次に進むためのポイント

- PHP文法の基礎 / HTML・CSSの強化 / セッション・バリデーションの実装演習
- ポイント: “読める → 書ける → 設計できる”の順で伸ばす

### p.14 第6章 まとめ

- 社員名簿/TODOで「入力→処理→保存→表示」を体験
- 行番号で処理の順番を追うと理解が深まる
- 実務ではDBと安全対策を前提に発展させる
