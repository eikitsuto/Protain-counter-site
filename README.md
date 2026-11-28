# まいにちたんぱく サイト

アプリ「まいにちたんぱく」の紹介・サポート・プライバシーポリシーの、GitHub Pages 用の静的サイト。

- `index.html`: 紹介（App Store の「マーケティング URL」）
- `support.html`: サポート（App Store の「サポート URL」）
- `privacy.html`: プライバシーポリシー（App Store の「プライバシーポリシー URL」）
- `images/icon.png`: アプリのアイコン（`AppIcon.png` を 512px に縮小）
- `images/screen-*.jpg`: シミュレーターで `-screenshotDemo` を付けて撮った画面

## 公開前に直すところ

- App Store のボタン: `index.html` の「App Store で近日公開」を、公開後にストアの URL に置き換える
- お問い合わせフォーム: `support.html` の「お問い合わせフォーム」のリンク（いまは `#`）を Google フォームの URL にする

## 公開（GitHub Pages）

リポジトリの Settings → Pages → Build and deployment で、Branch を `main` / `/ (root)` にする。
URL は `https://eikitsuto.github.io/Protain-counter-site/`。

## 手元で見る

```bash
python3 -m http.server 8000
```
