# 4. 様々なCSSプロパティ

- 講座: HTML/CSS講座 基礎
- スライド数: 74枚

## 要約

CSSで頻繁に使用するプロパティを「テキスト・フォント」「背景」「ボックス（サイズ・余白・境界線）」「配置（position・float・clear・display）」の4つのカテゴリに分けて体系的に学ぶ単元です。ボックスモデルの仕組みやショートハンド記述、各プロパティの値による表示の違いをコード例と実行結果を通じて理解できます。

---

## 4-1. テキストとフォントに関するプロパティ

### テキストに関するプロパティ
- **text-align**: 行の文字揃え（`left` デフォルト / `right` / `center` / `justify` / `start` / `end`）
- **line-height**: 行の高さ（数値倍率 / 長さ / パーセント / `normal`）
- **text-indent**: 段落1行目のインデント（長さ / パーセント / 負の値）
- **color**: 文字色（キーワード / 16進数 `#RRGGBB` / 関数 `rgb()`, `rgba()`, `hsl()`, `hsla()`）
- その他: `letter-spacing`, `word-spacing`, `writing-mode: vertical-rl`, `line-break`, `word-break: keep-all`, `text-decoration-line`, `text-decoration`, `text-transform`, `text-overflow: ellipsis`

```css
.left-align {text-align: left;}
.right-align {text-align: right;}
.center-align {text-align: center;}
.styled-text {line-height: 1.8; text-indent: 2em;}
h1 {color: rgb(255, 0, 0);}
h2 {background-color: rgba(0, 0, 255, 0.5);}
```

### フォントに関するプロパティ
- **font-style**: `normal` / `italic`（正式な斜体）/ `oblique`（簡易的な傾斜）
- **font-weight**: `normal`（400相当）/ `bold`（700相当）/ 数値
- **font-size**: 絶対値（`xx-small`〜`xx-large`）/ パーセント / 単位付き（`px`, `em`, `rem`, `pt`）
- **font-family**: カンマ区切りで優先順に指定（例: `"Times New Roman", Times, serif`）
- **font**: ショートハンドプロパティ（`font: italic bold 16px/1.5 "Arial", sans-serif;`）

---

## 4-2. 背景に関するプロパティ

- **background-color**: 背景色を指定（キーワード / 16進数 / 関数）
- **background-image**: 背景画像を指定（`url('./common/images/example.jpg')`）
- **background-size**: 背景画像のサイズ（`auto` デフォルト / `cover` 領域全体を覆う / `contain` 領域内に収める）
- **background-position**: 背景画像の位置（`top`/`center`/`bottom`、`left`/`center`/`right`、`px`、`%`）
- **background-repeat**: 背景画像の繰り返し（`repeat` / `repeat-x` / `repeat-y` / `no-repeat`）
- **background**: ショートハンドプロパティ

```css
.image {
  background: url('./common/images/example.jpg') no-repeat center center / cover;
  height: 1000px;
  width: 1000px;
}
```

---

## 4-3. ボックスに関するプロパティ①

### ボックスモデル
内側から以下の4層で構成される：
1. **コンテンツ**（`width` / `height`）
2. **パディング**（`padding`）
3. **ボーダー**（`border`）
4. **マージン**（`margin`）

### サイズに関するプロパティ
- `width` / `height`: コンテンツ領域の幅と高さ
- `max-width` / `max-height`: 最大の幅と高さ
- `min-width` / `min-height`: 最小の幅と高さ
- `box-sizing`: `content-box`（デフォルト：コンテンツのみ）/ `border-box`（パディングとボーダーを含む）/ `inherit`

### 余白に関するプロパティ
- `margin`: ボックスの外側（ボーダーの外側）の余白
- `padding`: ボックスの内側（ボーダーの内側）の余白

```css
.m1 { width:100px; height:100px; background-color: orange; margin:10px; }
.m4 { width:100px; height:100px; background-color: orange; margin:10px 20px 30px 40px; }
.p1 { width:100px; height:100px; background-color: orange; padding:10px; }
.p4 { width:100px; height:100px; background-color: orange; padding:10px 20px 30px 40px; }
```

### 境界線に関するプロパティ
- `border`: 枠の太さ・スタイル（`solid`, `dashed`, `double`, `dotted`, `groove`）・色を指定
- `border-top` / `border-bottom` / `border-left` / `border-right` / `border-radius`

```css
.border { margin: 20px; padding: 10px; border: 2px solid #333; }
.border-rounded { border: 2px solid #6c757d; border-radius: 10px; }
```

---

## 4-4. ボックスに関するプロパティ②

### position
- `static`: 通常の文書の流れ（`top`/`right`/`bottom`/`left`は無効）
- `relative`: 本来の表示位置を基準に相対移動
- `absolute`: 最も近い位置指定済み親要素を基準に相対移動
- `fixed`: ビューポート（表示領域）を基準に固定配置

```css
.relative-box { position: relative; top: 10px; left: 20px; }
.absolute-box { position: absolute; top: 50px; right: 10px; }
.fixed-box { position: fixed; bottom: 0; left: 0; }
```

### float / clear
- `float`: ボックスを浮かせて他の要素を周りに回り込ませる（例: `float: left;`）
- `clear`: `float` の影響を受けないように回り込みを解除する

### display
- `block`: ブロックレベル要素（全幅占有・改行）
- `inline`: インライン要素（横並び・幅はコンテンツ依存）
- `inline-block`: 横並びかつ幅・高さ指定可能
- `none`: 非表示（文書フローに影響なし）
- `flex` / `grid` / `inline-flex` / `inline-grid`: フレックス・グリッドコンテナ
