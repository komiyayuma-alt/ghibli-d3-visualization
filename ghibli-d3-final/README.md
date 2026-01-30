# ghibli-d3-final (提出用)

## 中身
- index.html : トップ
- a.html : A（静的）公開年 × 評価（折れ線）
- b.html : B（動的）上映時間 × 評価（散布図＋Tooltip）
- c.html : C（最終）フィルタ＋brush＋表のダッシュボード（y軸は評価固定）

## 実行（ローカル）
- VSCode の Live Server で `index.html` を開くのが簡単

## 公開（GitHub Pages）
1. このフォルダをそのままGitHubリポジトリに置く
2. Settings → Pages → Branch: main / folder: /(root)
3. URL例：
   - https://<user>.github.io/<repo>/
   - https://<user>.github.io/<repo>/a.html
   - https://<user>.github.io/<repo>/b.html
   - https://<user>.github.io/<repo>/c.html

## データについて
`data/ghibli.csv` はデモ用のサンプル値です。
同じ列（title, year, duration_min, director, imdb_rating, worldwide_gross_musd）を維持して値を差し替えると、そのまま動きます。
