# 分身司令塔ハブ（PWA・クリーン版）

スマホのホーム画面に置けて、オフラインでも開ける「分身に振る」入口。
入力 → 最適な分身を提案 → その分身として動かすプロンプト生成 → コピー → Claudeに貼る。

**会社固有情報は一切含みません**（公開しても安全）。完全クライアント完結・API不使用・**追加費用0円**。

## ファイル一式
| ファイル | 役割 |
|---|---|
| index.html | 本体（PWA対応済） |
| manifest.webmanifest | アプリ情報（名前・アイコン・全画面表示） |
| sw.js | Service Worker（オフライン化） |
| icon-192/512/180.png | アイコン |
| .nojekyll | GitHub Pages用（Jekyll無効化） |

## GitHub Pages で公開する（自分で）
1. GitHubで新規リポジトリ（Public）を作成
2. このフォルダの中身をすべて push
3. リポジトリ → Settings → Pages → Source: `Deploy from a branch` → Branch: `main` / `/ (root)` → Save
4. 数分後 `https://<ユーザー名>.github.io/<リポジトリ名>/` で公開

## スマホでアプリにする（インストール）
1. スマホのブラウザで公開URLを開く
2. Android (Chrome)：「＋ ホーム画面に追加」ボタン、またはメニュー → アプリをインストール
3. iPhone (Safari)：共有ボタン → 「ホーム画面に追加」
4. ホーム画面のアイコンから起動（全画面・オフライン可）

## 更新の反映
内容を変えたら sw.js の `agent-hub-v1` の数字を上げて push すると、次回起動時に最新へ更新される。

## ローカルで試す
```
py -m http.server 8000
# ブラウザで http://localhost:8000 を開く（localhostはPWAが動く）
```

## 公開前チェック（推奨）
- コミットの身元（名前・メール）が意図したものか
- `git log` に出したくない情報が無いか
