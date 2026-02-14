# 📱 挨拶アプリ - PWAセットアップガイド

## 📦 含まれているファイル

1. **index.html** - メインHTMLファイル（PWA対応版）
2. **manifest.json** - PWAマニフェスト（アプリ情報）
3. **sw.js** - Service Worker（オフライン対応）
4. **icon-192.png** - アプリアイコン（192x192）
5. **icon-512.png** - アプリアイコン（512x512）

## 🚀 使い方

### ローカルでテストする場合

1. すべてのファイルを同じフォルダに配置
2. HTTPSサーバーで起動（Service WorkerにはHTTPS必須）

```bash
# Python 3を使う場合
python3 -m http.server 8000

# Node.jsのhttp-serverを使う場合
npx http-server -p 8000
```

3. ブラウザで `http://localhost:8000` を開く

### Webサーバーにデプロイする場合

1. すべてのファイルをサーバーにアップロード
2. HTTPS環境で公開（PWAには必須）
3. ブラウザでアクセス

## ✅ PWAインストール方法

### Android Chrome
1. サイトにアクセス
2. メニュー（⋮）→「ホーム画面に追加」
3. アイコンがホーム画面に追加されます

### iOS Safari
1. サイトにアクセス
2. 共有ボタン（□↑）→「ホーム画面に追加」
3. アイコンがホーム画面に追加されます

### PC Chrome
1. サイトにアクセス
2. アドレスバー右端の「インストール」アイコンをクリック
3. デスクトップアプリとして起動できます

## 🔧 実装されている機能

✅ オフライン動作
✅ ホーム画面へのアイコン追加
✅ スタンドアロンモード（ブラウザUIなし）
✅ キャッシュ機能
✅ iOS対応
✅ レスポンシブデザイン

## 🎨 カスタマイズ方法

### アプリ名を変更
`manifest.json` の `name` と `short_name` を編集

### テーマカラー変更
`manifest.json` と `index.html` の `theme_color` を変更

### アイコン変更
`icon-192.png` と `icon-512.png` を差し替え

## 📝 注意事項

- Service WorkerはHTTPS環境でのみ動作します（localhost除く）
- 初回アクセス後、2回目以降はオフラインでも動作します
- キャッシュを更新する場合は `sw.js` の `CACHE_NAME` を変更してください

## 🐛 トラブルシューティング

### インストールボタンが表示されない
- HTTPSで公開されているか確認
- manifest.jsonとService Workerが正しく登録されているか確認
- ブラウザの開発者ツール → Application → Manifest で確認

### オフラインで動かない
- Service Workerが登録されているか確認（開発者ツール → Application → Service Workers）
- 一度オンライン状態でアクセスしてキャッシュを作成する必要があります

### キャッシュが更新されない
- `sw.js` の `CACHE_NAME` を `'greeting-app-v2'` など別名に変更
- ブラウザでハードリロード（Ctrl+Shift+R）
