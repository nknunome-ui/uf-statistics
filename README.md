# UF 戦術ボード — PWA

アルティメットフリスビー チーム共有戦術ボードアプリ

## ファイル構成

```
uf-tactics-pwa/
├── index.html      ← メインアプリ
├── manifest.json   ← PWA設定
├── sw.js           ← オフライン対応 Service Worker
├── icons/
│   ├── icon-192.png  ← アプリアイコン（要作成）
│   └── icon-512.png  ← アプリアイコン（要作成）
└── README.md
```

## 機能

- フィールドに選手・ディスクを配置
- 矢印で動きを描く
- プリセットフォーメーション（ホリゾンタル・バーティカル・ゾーン・エンドゾーン）
- プレイの保存・読み込み
- **チームコードで共有**（同デバイスはlocalStorage、クロスデバイスはバックエンド推奨）
- メモ・指示の管理
- オフライン動作（キャッシュ）

## GitHub Pages での公開手順（無料・5分）

1. GitHubアカウントを作成 → https://github.com
2. 新しいリポジトリを作成（例: `uf-tactics`）
3. このフォルダの中身をすべてアップロード
4. Settings → Pages → Source: main branch → Save
5. `https://ユーザー名.github.io/uf-tactics/` でアクセス可能に！
6. スマホでアクセスして「ホーム画面に追加」

## アイコンの作成

192×192px と 512×512px のPNG画像を `icons/` フォルダに置いてください。
無料ツール: https://www.favicon-generator.org/

## チーム共有をクロスデバイスで動かすには

現状はlocalStorageを使った疑似共有です。
本格的なクロスデバイス共有には以下を推奨：

- **Firebase Realtime Database**（無料枠あり）
  - firebaseapp.comでプロジェクト作成
  - `shareCurrentPlay()` 関数をFirebase Setに変更

- **Supabase**（PostgreSQL、無料枠あり）

## スマホへのインストール方法

### iPhone (Safari)
1. SafariでアプリのURLを開く
2. 下の共有ボタンをタップ
3. 「ホーム画面に追加」を選択

### Android (Chrome)
1. Chromeでアプリのサイトを開く
2. アドレスバー右のメニュー → 「アプリをインストール」
3. または「ホーム画面に追加」
