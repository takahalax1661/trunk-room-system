# トランクルーム管理システム

トランクルーム（貸倉庫）の予約・契約・利用状況を一元管理するWebアプリケーションです。

## 概要

本システムは、トランクルーム事業者が保有する部屋の空き状況管理・顧客管理・契約管理を効率化することを目的としています。

## 主な機能

- **部屋管理**: 部屋番号・サイズ・料金・空き状況の管理
- **顧客管理**: 顧客情報の登録・編集・検索
- **契約管理**: 契約の締結・更新・解約処理
- **予約管理**: オンライン予約の受付・確認・キャンセル
- **請求管理**: 月次請求書の自動生成・送付
- **ダッシュボード**: 稼働率・売上などのKPIをリアルタイム表示

## 技術スタック

| 区分 | 技術 |
|------|------|
| フロントエンド | React / TypeScript |
| バックエンド | Node.js / Express |
| データベース | PostgreSQL |
| 認証 | JWT |
| インフラ | Docker / AWS |

## セットアップ

```bash
# リポジトリをクローン
git clone https://github.com/takahalax1661/trunk-room-system.git
cd trunk-room-system

# 依存関係をインストール
npm install

# 環境変数を設定
cp .env.example .env

# 開発サーバーを起動
npm run dev
```

## 環境変数

`.env` ファイルに以下の変数を設定してください。

```
DATABASE_URL=postgresql://user:password@localhost:5432/trunkroom
JWT_SECRET=your_secret_key
PORT=3000
```

## ディレクトリ構成

```
trunk-room-system/
├── src/
│   ├── controllers/   # ルートハンドラー
│   ├── models/        # データモデル
│   ├── routes/        # APIルート定義
│   ├── services/      # ビジネスロジック
│   └── utils/         # ユーティリティ関数
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── hooks/
│   └── public/
├── docs/              # ドキュメント
├── tests/             # テストコード
└── docker-compose.yml
```

## ライセンス

MIT License
