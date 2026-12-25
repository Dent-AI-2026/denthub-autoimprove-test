# denthub-autoimprove-test

DentHub の自動改善（GitHub の書き口・T1159）を試すための見本のサイトです。実在の医院ではありません。
`site/` を GitHub Actions で GitHub Pages に公開します（push で公開＝医院の制作会社のよくある形の見本）。

`site/kyosei/`・`site/shinbi/` は PHP で組み立てるページの見本です（公開の前に Actions で PHP を通します）。
`develop` に DentHub が commit し、`main` に入れると公開される形の試験にも使います。
