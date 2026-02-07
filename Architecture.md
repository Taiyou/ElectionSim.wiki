# システムアーキテクチャ

## 全体構成

```
┌─────────────────────────────────────────────────────┐
│                    Frontend (Next.js)                │
│                   http://localhost:3000               │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │
│  │ Dashboard │ │Battlegrnd│ │Proportion│ │District│ │
│  └──────────┘ └──────────┘ └──────────┘ └────────┘ │
│                       │ SWR / fetch                  │
└───────────────────────┼──────────────────────────────┘
                        │ REST API
┌───────────────────────┼──────────────────────────────┐
│                  Backend (FastAPI)                    │
│                 http://localhost:8000                  │
│                                                       │
│  ┌─────────┐  ┌──────────────────────────────────┐   │
│  │API Router│  │     Prediction Pipeline           │   │
│  │         │  │  ┌───────────┐ ┌──────────────┐  │   │
│  │/predict │  │  │ Perplexity│ │   Grok       │  │   │
│  │/district│  │  │ (ニュース) │ │ (SNS世論)    │  │   │
│  │/summary │  │  └─────┬─────┘ └──────┬───────┘  │   │
│  │/battle  │  │        └───────┬───────┘          │   │
│  │/proport │  │          ┌─────▼─────┐            │   │
│  └─────────┘  │          │  Claude   │            │   │
│               │          │ (統合判定) │            │   │
│               │          └───────────┘            │   │
│               └──────────────────────────────────┘   │
│                        │                              │
│  ┌─────────────────────▼──────────────────────────┐  │
│  │              Database (SQLAlchemy)               │  │
│  └─────────────────────┬──────────────────────────┘  │
└────────────────────────┼─────────────────────────────┘
                         │
┌────────────────────────▼─────────────────────────────┐
│            PostgreSQL 16 / SQLite                     │
│  ┌──────────┐ ┌──────────┐ ┌────────────────────┐   │
│  │districts │ │candidates│ │predictions         │   │
│  │parties   │ │prop_block│ │prediction_history  │   │
│  └──────────┘ └──────────┘ └────────────────────┘   │
└──────────────────────────────────────────────────────┘
```

## ディレクトリ構成

```
replication-horiemonAI/
├── backend/
│   ├── app/
│   │   ├── main.py                 # FastAPIエントリーポイント
│   │   ├── config.py               # 設定管理 (Pydantic Settings)
│   │   ├── api/                    # APIルーター群
│   │   ├── models/                 # SQLAlchemy ORMモデル
│   │   ├── schemas/                # リクエスト/レスポンススキーマ
│   │   ├── services/               # ビジネスロジック
│   │   ├── prompts/                # AIプロンプト定義
│   │   ├── db/                     # DB接続・シード
│   │   ├── scheduler/              # APSchedulerジョブ
│   │   ├── utils/                  # ユーティリティ
│   │   └── data/                   # マスターデータ (JSON)
│   ├── tests/                      # テストスイート
│   ├── pyproject.toml
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── app/                    # Next.js App Router
│   │   ├── components/             # Reactコンポーネント
│   │   ├── lib/                    # APIクライアント・定数
│   │   └── types/                  # TypeScript型定義
│   ├── package.json
│   └── Dockerfile
├── scripts/                        # 運用スクリプト
├── docker-compose.yml
└── .env.example
```

## データフロー

### 予測実行フロー

```
1. スケジューラー / 手動実行
        │
2. 都道府県を並列処理（最大5件同時）
        │
   ┌────┴────┐
   │         │
3a. Perplexity    3b. Grok
   (ニュース分析)    (SNS分析)
   │         │
   └────┬────┘
        │
4. Claude（統合分析・予測）
        │
5. DB保存（predictions, prediction_history）
        │
6. 比例ブロック予測（11ブロック）
        │
7. バッチサマリー生成
```

### APIリクエストフロー

```
ブラウザ → Next.js (SSR/ISR) → FastAPI → SQLAlchemy → PostgreSQL
```

## 主要設計パターン

| パターン | 適用箇所 |
|---------|---------|
| オーケストレーター | `prediction_pipeline.py` - AI分析の統合制御 |
| リポジトリ | SQLAlchemy ORM によるデータアクセス抽象化 |
| ファクトリ | `openrouter_client.py` - モデル別クライアント生成 |
| スケジューラー | APScheduler による定期実行 |
| ISR | Next.js の Incremental Static Regeneration (20分間隔) |
