# minicalc-legal

MiniCalc（電卓 プライベートボルト）の利用規約とプライバシーポリシーを公開する静的サイト。
GitHub Pages で配信し、App Store Connect とアプリ内リンクから参照する。

## 公開URL（予定）

- ランディング: `https://hiro0211.github.io/minicalc-legal/`
- 利用規約 (JP): `https://hiro0211.github.io/minicalc-legal/terms/`
- 利用規約 (EN): `https://hiro0211.github.io/minicalc-legal/terms/en/`
- プライバシー (JP): `https://hiro0211.github.io/minicalc-legal/privacy/`
- プライバシー (EN): `https://hiro0211.github.io/minicalc-legal/privacy/en/`

## ファイル構成

```
.
├── index.html            # ランディング
├── 404.html
├── terms/
│   ├── index.html        # 利用規約 (JP)
│   └── en/index.html     # Terms (EN)
├── privacy/
│   ├── index.html        # プライバシーポリシー (JP)
│   └── en/index.html     # Privacy (EN)
├── assets/
│   ├── css/style.css
│   └── icons/favicon.svg
├── .nojekyll             # Jekyll を無効化（純HTML配信）
└── README.md
```

## ローカルプレビュー

```bash
cd /Users/arimurahiroaki/minicalc-legal
python3 -m http.server 8000
# → http://localhost:8000/ をブラウザで開く
```

## GitHub Pages 公開手順

1. GitHub 上で `minicalc-legal` リポジトリを Public で作成
2. ローカルのこのディレクトリを push:
   ```bash
   git remote add origin https://github.com/hiro0211/minicalc-legal.git
   git push -u origin main
   ```
3. リポジトリの **Settings → Pages** を開く
4. **Source**: "Deploy from a branch"、**Branch**: `main` / `/ (root)` を選択して保存
5. 数分後に上記URLで公開される

## TODO（公開前）

- [ ] サポート用メールアドレスを取得し、`[SUPPORT_EMAIL]` プレースホルダを全置換
   - ファイル: `privacy/index.html`、`privacy/en/index.html`、`terms/index.html`、`terms/en/index.html`
- [ ] MiniCalc アプリ側の URL プレースホルダ置換
   - `MiniCalc/Vault/Settings/SettingsView.swift:119-121`
   - `MiniCalc/Paywall/PaywallView.swift` の規約・プライバシーリンク
- [ ] App Store Connect の **App Information → Privacy Policy URL** に上記プライバシーURL（JP）を登録
- [ ] App Store Connect の **License Agreement** は "Standard Apple License Agreement" を採用（追加ライセンスは本サイトで補完）
- [ ] App Description 末尾に利用規約URLを追記
- [ ] 法的レビュー（弁護士確認）

## 更新運用

- 内容を変更したら、各HTMLの「最終更新日 / Last updated」を更新する
- 重大な変更時はアプリ内通知を出す（`AppState` 経由）
- 改定履歴は git log で追跡
