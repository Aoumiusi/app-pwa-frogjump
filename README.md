# Frog Jump Game

カエルが花を避けながら鳥を捕まえるPWAゲームアプリ。

## 概要

- カエルを操作して鳥を捕まえてスコアを稼ぐ
- 花に当たるとゲームオーバー
- スマートフォン・PC両対応（縦横どちらでもプレイ可能）
- PWA対応：ホーム画面に追加してオフラインでも遊べる

## 操作方法

- **PC**: キーボードの矢印キーまたはWASD
- **スマートフォン**: 画面スワイプまたはタップ

## ファイル構成

```
app/
├── index.html        # メインゲーム画面
├── manual.html       # 操作説明ページ
├── manifest.json     # PWAマニフェスト
├── sw.js             # Service Worker
├── icon.svg          # アイコン（SVG）
├── icon-192.png      # アイコン 192x192
├── icon-512.png      # アイコン 512x512
├── icon-maskable-192.png  # マスカブルアイコン 192x192
└── icon-maskable-512.png  # マスカブルアイコン 512x512
```

## 技術スタック

- HTML5 Canvas
- Vanilla JavaScript
- PWA (Progressive Web App)
- Service Worker によるオフライン対応

## デプロイ

GitHub Pages で公開。`app/index.html` がエントリーポイント。
