# 上々 原価計算アプリ (jyoujyou-cost-calc)

①上々アプリ(`jyoujyou`)とは別の、原価計算専用の単体HTMLアプリ。ビルド不要。

## Firebase (①と共有、jyoujyou-shop2)

①と同じFirebaseプロジェクト`jyoujyou-shop2`に接続する(①自体は変更しない)。

- `prep/ingredientMaster` — ①の既存食材マスター。**読み取り専用**(単価編集は①側で行う)。
- `costCalcApp/orderMenuSnapshot` — オーダーシステムの全品目一覧。**読み取り専用**。
  `atsup0917-arch/jyoujyou-order-sync`リポジトリの`scripts/cost_calc_push.py`が書き込む
  想定だが、**2026-11時点ではユーザー判断により本番の自動連携(GitHub Actions)へは
  まだ組み込んでいない(手動運用)**。このパスにデータが無い場合、アプリは
  「品目データがまだありません」と表示する。
- `costCalcApp/itemRecipes/<code>` — 品目ごとのレシピ(本アプリ独自、読み書き)。
  `forName`フィールドで「保存時点の品名」を記録し、オーダーシステム側で品名が変わって
  いたら(日替わり番号の使い回し等)古いレシピを無効化して警告を出す仕組み。

## GitHub Pages

公開には**publicリポジトリが必須**(①②③④と同じ制約、GitHub無料プランではprivate
リポジトリでPagesを使えない)。

## 動作確認

`python3 -m http.server`+ブラウザで、コンソールエラーが無いこと・一覧表示・検索・
カテゴリ絞り込み・レシピ編集→保存→再読込後の永続化を確認してから公開する。
