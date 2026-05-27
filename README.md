# 読書記録トラッカー

- **スラグ**: reading-tracker-books
- **カテゴリ**: B:lifestyle
- **配分バケット**: 実用 (cycle2 5/5)
- **スコア**: F=10 N=5 V=8 FUN=6 R=1 / 総合=8.5

## 機能要旨

書名・著者・総ページ数を入力して本を登録 → 書籍カードクリックで現在ページを更新 → 自動進捗バー → 「📖 読了」ボタンでタイムスタンプ記録。ヘッダに4指標 (登録冊数 / 読了済 / 読書中 / 今月読了) を常時集計。下部に月別読了冊数ヒストグラム (棒グラフ)。読了取消・削除も可能。

## 使い方

1. 「新しい本を追加」フォームに書名・著者・総ページ数を入力 → 「＋ 本を追加」
2. 書籍カードをクリック / Enter キーでモーダルが開く
3. 「現在のページ」「総ページ数」を編集して「進捗保存」
4. 読了したら「📖 読了」で時刻記録 (緑カードに切替)
5. 月別読了集計は下部セクションに自動表示

## localStorage キー一覧

- `reading-tracker-books:books` — 全書籍配列 [{id, title, author, totalPages, currentPage, finishedAt, createdAt}]

## ビジュアル要件 (v1.2)

- 木目色背景 (amber-200 → amber-700 グラデ + 縦/横 woodgrain stripe)
- 書籍カードは perspective rotateY 3D 影 + 左端に背表紙風 ::before バー
- 進捗バーは amber 系グラデ、読了済は emerald グラデへ反転
- 読了済カード全体が green グラデに切替
- pop 出現アニメ + hover で回転戻し+translateY

## アクセシビリティ最低限 (v1.2)

- 全 input / button に `aria-label`
- モーダルは `role="dialog" aria-modal="true" aria-labelledby="modal-title"`
- 4指標 / 月別集計 / 統計値は `aria-live="polite"`
- 書籍カードに `role="button" tabindex="0"` + Enter/Space キー対応
- escapeHtml() を全 innerHTML 経由（書名・著者・ページ数・日付・タグ・カウント）に適用

## 外部依存

- Tailwind CDN のみ
- システムフォントスタック
- 外部 API・画像なし（書籍背表紙・木目は CSS のみ）

## 起動方法

`index.html` をブラウザで開く。
