# 📗 第10回：[WEB基礎] Web Server まとめノート

> [📚 総合目次](../../README.md) ｜ [📝 第10回 確認問題](../../quiz/by-lesson/lesson-10-quiz.md)

## ✅ この回の学習成果チェックリスト

- [ ] 代表的な脆弱性と対策方法を知る
- [ ] 単一プログラムで機能実装

## 📘 Webアプリケーション基礎 / 6. Webアプリケーション簡易サンプル

> [📄 完全テキスト](../../text/web-app-basics/06-web-app-simple-sample.md) ｜ [📘 単元別ノート](../web-app-basics/06-web-app-simple-sample.md)

### 📌 単元要約

PHPとCSVファイルを使った2つの簡易Webアプリ（「TODOアプリ」と「社員名簿」）のコードを通じて、「入力→検証→処理→保存→リダイレクト→一覧表示」という基本サイクルを学ぶ単元です。fopen/fgetcsv/fputcsvによるファイル操作、htmlspecialcharsによるXSS対策、header('Location: ...')によるリダイレクト、およびファイル保存とRDBの比較を解説しています。

### 📝 要点サマリー

- TODOアプリ（todo.php）は1ファイルでCSV読み込み・POST追加＆保存・リダイレクト・一覧表示を完結させている
- 社員名簿は list.php（一覧）・form.html（入力フォーム）・process.php（検証・追記保存・リダイレクト）の3ファイルに役割分離している
- POST処理後は header('Location: ...') と exit でリダイレクトし、二重送信を防ぎつつ一覧画面へ遷移させる
- HTML出力時は必ず htmlspecialchars() でエスケープ処理を行いXSSを防ぐ
- UTF-8で保存したHTMLファイルには <meta charset="utf-8"> を記述して文字化けを防ぐ
- CSV等のファイル保存は手軽だが同時更新や検索に弱いため、実務レベルでは同時性・検索・整合性に強いRDB（MySQL等）を採用する

### 💻 重要コマンド・コード例

**ページ4（TODOアプリ：追加＋一覧（CSV読み込み部））**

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

**ページ5（TODOアプリ：追加＋一覧（POST処理・CSV書き込み部））**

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

**ページ6（TODOアプリ：追加＋一覧（HTML出力部））**

```
<h1>TODO</h1>
<form method="post"><input name="title"><button>追加</button></form>
<ul>
  <?php foreach ($todos as $v): ?>
    <li><?= htmlspecialchars($v['title']) ?><?= $v['done'] ? '（完了）' : '' ?></li>
  <?php endforeach; ?>
</ul>
```

**ページ8（社員名簿：一覧表示（CSV読み込み部））**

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

**ページ9（社員名簿：一覧表示（HTML出力部））**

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

**ページ10（社員名簿：追加フォーム）**

```
<meta charset="utf-8">
<h1>追加</h1>
<form action="process.php" method="post">
  <input name="name">
  <input name="dept">
  <input type="submit" value="送信">
</form>
```

**ページ11（社員名簿：追加処理）**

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

### 📖 重要用語の解説

| 用語 | 意味・解説 |
|---|---|
| fopen / fgetcsv / fputcsv / fclose | PHPでCSVファイルを開き（'r'読込/'w'上書/'a'追記）、1行ずつ読み書きして閉じるファイル操作関数群。 |
| header('Location: ...') + exit | HTTPレスポンスのLocationヘッダで指定URLへリダイレクトし、以降のPHP実行を終了させる定番パターン。 |
| $_SERVER['REQUEST_METHOD'] | 現在のHTTPリクエストのメソッド（'GET' や 'POST' など）を取得するPHPのスーパーグローバル変数。 |
| trim() / ??（Null合体演算子） | trim()は文字列前後の空白を除去し、??は左辺が未定義・nullのときに右辺のデフォルト値を返す。 |
| <meta charset="utf-8"> | HTMLファイルの文字エンコーディングがUTF-8であることをブラウザに伝え、文字化けを防ぐタグ。 |
| ファイル保存 vs RDB | ファイル（CSV/JSON）は手軽だが同時更新や検索に弱く、RDB（MySQL等）は構築コストがあるが同時性・検索・整合性に強い。 |

### ✍️ 自分のメモ

> ここに分からなかった点・覚えたいことを書く
