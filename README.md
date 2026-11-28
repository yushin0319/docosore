# docosore

世界地図上で国を選択・検索し、9 指標（人口・GDP・面積等）を比較・可視化する Next.js アプリ。GitHub description: 「どこそれ？を解決する地図」。

- **本番**: https://docosore.vercel.app

## スタック

- Framework: Next.js（App Router）/ React / TypeScript
- UI: MUI + Emotion（`@mui/material-nextjs` の `AppRouterCacheProvider`）
- Map: Leaflet + react-leaflet
- データ: CSV（PapaParse）+ GeoJSON。国旗は i18n-iso-countries で ISO 3166 の 2 文字コードに変換し、flagcdn.com の画像を表示
- テスト: vitest + @testing-library/react + happy-dom
- Lint: Biome / Husky + lint-staged
- パッケージマネージャ: npm（`package-lock.json`）
- `package.json` の `overrides`（`postcss` / `sharp`）は推移的依存の脆弱性対応

## 機能

- 地図上で国をクリック、または検索バーで国名検索 → 国を選択して国情報カード（国旗・9 指標）を表示
- スマホ幅（600px 以下）では選択した国へ Leaflet の flyTo で地図を移動
- ランキングタブで指標を切り替え、上位 10 国を表示。スライダーで選んだ上位 N 国を地図上で濃淡表示
- About ページ（`/about`）でデータソース・加工方法・データの時点を説明（画面内にリンクは無く、URL を直接開く）

## 開発

```bash
npm install
npm run dev          # :3000
npm run build
npm test             # vitest run（単発）
npm run lint         # Biome
```

## デプロイ

- Vercel（main push で自動）
- CI（`.github/workflows/ci.yml`）: lint（`biome check .`）/ typecheck（`tsc --noEmit`）/ build / test の 4 ジョブ。PR レビュー: `gemini-review.yml`、Dependabot の自動マージ: `dependabot-automerge.yml`
