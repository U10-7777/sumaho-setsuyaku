# スマホ料金診断

今の月額・データ使用量・通話の仕方から、格安SIMやサブブランドに乗り換えた場合の年間節約額と合うプランを出す静的サイト。

## ファイル
- index.html … 診断ページ（HTML/CSS/JavaScript、外部サーバー不要）
- plans.json … 料金データ。料金が変わったらここだけ直す
- .nojekyll … GitHub Pages でそのまま配信するための空ファイル

## 料金の更新手順（月1回）
1. plans.json の各プランの source.url を開き、料金が変わっていないか確認する
2. 変わっていたら tiers（gb と price）や callOptions、discounts を直す
3. 先頭の "checked" を確認した日付にする
4. 期限つきの割引は "until": "YYYY-MM-DD" を付けると、期限後は自動で計算から外れる

## 手元での確認
plans.json を読み込むため、index.html をダブルクリックで開くと表示されない。
フォルダで `python -m http.server 8000` を実行し、ブラウザで http://localhost:8000 を開く。
