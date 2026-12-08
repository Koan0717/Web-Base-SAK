# 📝 第11回：[WEB基礎] Web Server 確認問題

> [📚 総合目次](../../README.md) ｜ [📗 第11回 まとめノート](../../notes/by-lesson/lesson-11.md)
- 収録単元: 1 単元 ／ 問題数: **3 問**
- 答えと解説は `<details>` をクリックすると開きます。

## 6. Webアプリケーション簡易サンプル（第10回・第11回）

> 復習リンク: [📘 単元勉強ノート](../../notes/web-app-basics/06-web-app-simple-sample.md) ｜ [📄 テキスト](../../text/web-app-basics/06-web-app-simple-sample.md)

### 問1（通し #1）【選択】

社員名簿の process.php で、既存の members.csv の末尾に新しい1行を追記するために使用している fopen のモードはどれか？

- A. 'r'
- B. 'w'
- C. 'a'
- D. 'x'

<details><summary>答えと解説</summary>

**答え:** C. 'a'

'r'は読み込み、'w'は上書き、'a'は末尾への追記（append）モードです。

</details>

### 問2（通し #2）【穴埋め】

PHPでデータを保存した後に一覧画面へ遷移させる際は、header('Location: list.php'); を実行した直後に [ ____ ]; を書いて処理を終了させる。

<details><summary>答えと解説</summary>

**答え:** exit

header('Location: ...') だけではスクリプトの実行が続いてしまうため、直後に exit; を記述します。

</details>

### 問3（通し #3）【選択】

CSVやJSONによるファイル保存と比較した、RDB（MySQL等）のメリットとして正しいものはどれか？

- A. DBサーバの構築や運用が一切不要である
- B. 同時更新・検索・整合性に強く、複雑な条件での抽出が得意である
- C. SQLを学ぶ必要がなく初学者でも即座に使える
- D. 出力時のXSS対策（htmlspecialchars）が不要になる

<details><summary>答えと解説</summary>

**答え:** B. 同時更新・検索・整合性に強く、複雑な条件での抽出が得意である

ファイル保存は手軽ですが同時更新の競合や検索速度に弱く、実務では同時性・検索・整合性に強いRDBが使われます。

</details>
