# システムアーキテクチャ

## 全体構成

```
┌──────────────────────────────────────────────────────────────────┐
│                      Frontend (Next.js 14)                       │
│                     http://localhost:3000                         │
│                                                                  │
│  ┌──────────┐ ┌────────┐ ┌──────┐ ┌────────┐ ┌───────────────┐ │
│  │Dashboard │ │  Map   │ │ News │ │YouTube │ │   Personas    │ │
│  │          │ │(地図)  │ │      │ │        │ │ (有権者類型)  │ │
│  └──────────┘ └────────┘ └──────┘ └────────┘ └───────────────┘ │
│  ┌──────────┐ ┌────────┐ ┌──────┐ ┌────────┐ ┌───────────────┐ │
│  │Battlegrnd│ │Proport.│ │Models│ │District│ │  How It Works │ │
│  └──────────┘ └────────┘ └──────┘ └────────┘ └───────────────┘ │
│                       │ SWR / fetch (ISR 20min)                  │
└───────────────────────┼──────────────────────────────────────────┘
                        │ REST API (JSON)
┌───────────────────────┼──────────────────────────────────────────┐
│                  Backend (FastAPI)                                │
│                 http://localhost:8000                             │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │                    API Routers (8)                         │   │
│  │  predictions │ districts │ proportional │ youtube          │   │
│  │  news        │ personas  │ prompts      │ health           │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │              Prediction Pipeline (orchestrator)            │   │
│  │                                                            │   │
│  │  ┌──────────────┐  ┌──────────────┐                       │   │
│  │  │  Perplexity  │  │    Grok      │  ← asyncio.gather     │   │
│  │  │  (ニュース)   │  │  (SNS世論)   │                       │   │
│  │  └──────┬───────┘  └──────┬───────┘                       │   │
│  │         └────────┬────────┘                                │   │
│  │            ┌─────▼──────┐                                  │   │
│  │            │   Claude   │                                  │   │
│  │            │ (統合判定)  │                                  │   │
│  │            └────────────┘                                  │   │
│  └──────────────────────────────────────────────────────────┘   │
│                                                                  │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────────────┐     │
│  │  APScheduler │  │ OpenRouter   │  │  SQLAlchemy 2.0   │     │
│  │  (定期実行)   │  │  Client      │  │   (async ORM)     │     │
│  └──────────────┘  └──────────────┘  └─────────┬─────────┘     │
└─────────────────────────────────────────────────┼────────────────┘
                                                  │
┌─────────────────────────────────────────────────▼────────────────┐
│                  PostgreSQL 16 / SQLite                           │
│                                                                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────────┐  │
│  │ parties  │ │districts │ │candidates│ │  predictions      │  │
│  │ (13政党) │ │ (289区)  │ │(1100+名) │ │  prediction_hist  │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────────┘  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌───────────────────┐  │
│  │prop_block│ │prop_pred │ │ youtube  │ │  news / polling   │  │
│  │(11ブロック)│ │(議席配分)│ │(ch/video)│ │(記事/世論/報道量) │  │
│  └──────────┘ └──────────┘ └──────────┘ └───────────────────┘  │
└──────────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────────┐
│                     persona_data/ (CSV/JSON)                     │
│  ┌───────────────┐ ┌──────────────┐ ┌─────────────────────────┐│
│  │ 有権者ペルソナ │ │ 都道府県統計 │ │ 選挙区別CSV (6ファイル) ││
│  │ (12類型)      │ │ (47件)       │ │ (人口/経済/政治/争点)   ││
│  └───────────────┘ └──────────────┘ └─────────────────────────┘│
└──────────────────────────────────────────────────────────────────┘
```

## ディレクトリ構成

```
ElectionSim/
├── backend/
│   ├── app/
│   │   ├── main.py                  # FastAPIエントリーポイント
│   │   ├── config.py                # 設定管理 (Pydantic Settings)
│   │   ├── api/                     # APIルーター群 (8ルーター)
│   │   │   ├── predictions.py       # 予測API
│   │   │   ├── districts.py         # 選挙区API (地図対応)
│   │   │   ├── proportional.py      # 比例代表API
│   │   │   ├── youtube.py           # YouTube分析API
│   │   │   ├── news.py              # ニュース・世論調査API
│   │   │   ├── personas.py          # ペルソナAPI [NEW]
│   │   │   ├── prompts.py           # プロンプト確認API
│   │   │   └── health.py            # ヘルスチェック
│   │   ├── models/                  # SQLAlchemy ORM (14テーブル)
│   │   ├── schemas/                 # Pydanticスキーマ
│   │   ├── services/                # ビジネスロジック (5サービス)
│   │   ├── prompts/                 # AIプロンプトテンプレート
│   │   ├── db/                      # DB接続・シードデータ
│   │   ├── scheduler/               # APScheduler定期実行
│   │   ├── utils/                   # ログ・レート制限・JSONパーサー
│   │   └── data/                    # マスターデータ (JSON/CSV)
│   │       ├── parties.json         # 13政党
│   │       ├── prefectures.json     # 47都道府県
│   │       ├── proportional_blocks.json  # 11比例ブロック
│   │       ├── districts_sample.json     # 289選挙区 + 候補者
│   │       └── candidates.csv       # 実候補者名 (日経出典)
│   ├── pyproject.toml
│   └── Dockerfile
├── frontend/
│   ├── src/
│   │   ├── app/                     # Next.js App Router (11ページ)
│   │   │   ├── page.tsx             # ダッシュボード
│   │   │   ├── map/page.tsx         # 地図表示 [NEW]
│   │   │   ├── youtube/page.tsx     # YouTube分析
│   │   │   ├── news/page.tsx        # ニュース
│   │   │   ├── personas/page.tsx    # ペルソナ [NEW]
│   │   │   ├── models/page.tsx      # モデル比較
│   │   │   ├── battleground/        # 接戦区
│   │   │   ├── proportional/        # 比例代表
│   │   │   ├── district/[id]/       # 選挙区詳細
│   │   │   └── how-it-works/        # 仕組み解説
│   │   ├── components/
│   │   │   ├── layout/              # Header, Footer
│   │   │   ├── charts/              # グラフ・地図コンポーネント
│   │   │   │   ├── JapanMap.tsx     # 日本地図 [NEW]
│   │   │   │   ├── VotingFactorsChart.tsx      # 投票要因 [NEW]
│   │   │   │   ├── ArchetypeDistributionChart.tsx  # 類型分布 [NEW]
│   │   │   │   ├── SeatDistribution.tsx
│   │   │   │   ├── PollingChart.tsx
│   │   │   │   └── ...
│   │   │   ├── models/              # モデル比較カード [NEW]
│   │   │   └── prediction/          # 予測カード・候補者表示
│   │   ├── lib/                     # APIクライアント・定数
│   │   └── types/                   # TypeScript型定義 (300+行)
│   ├── public/
│   │   └── japan-prefectures.topojson  # 地図データ [NEW]
│   ├── package.json
│   └── Dockerfile
├── persona_data/                    # 有権者ペルソナ・統計 [NEW]
│   ├── persona_config.json          # 12有権者類型
│   ├── prefecture_demographics.json # 47都道府県人口統計
│   ├── socioeconomic_indicators.json
│   ├── political_tendencies.json
│   ├── regional_issues.json
│   ├── voter_profiles.json
│   ├── data_sources.csv             # データ出典一覧
│   ├── districts/                   # 選挙区別CSV (6ファイル)
│   └── youtube/                     # YouTubeデータ
├── scripts/                         # 運用スクリプト
├── docker-compose.yml
├── .env.example
└── README.md
```

## データフロー

### 予測実行フロー

```
1. スケジューラー (8:00/12:00/20:00 JST) or 手動実行
        │
2. マスターデータロード（47都道府県・289選挙区・候補者・13政党）
        │
3. 都道府県を並列処理（最大5件同時: PARALLEL_PREFECTURES）
        │
   ┌────┴────┐
   │         │
 3a. Perplexity    3b. Grok
   (sonar-pro)       (grok-3)
   ニュース分析      SNS世論分析
   │         │
   └────┬────┘
        │ asyncio.gather
4. Claude (claude-sonnet) で統合分析
   → 当選予測・信頼度・分析サマリー・候補者順位
        │
5. DB保存（predictions + prediction_history テーブル）
        │
6. 比例ブロック予測（11ブロック × 政党別議席配分）
        │
7. バッチサマリー生成（政党別総議席・過半数判定・接戦区数）
```

### APIリクエストフロー

```
ブラウザ → Next.js (SSR/ISR, revalidate: 1200s)
       → FastAPI (REST JSON)
       → SQLAlchemy 2.0 (async)
       → PostgreSQL / SQLite
```

### ペルソナデータフロー

```
persona_data/ (CSV/JSON)
       │
  バックエンド起動時にロード
       │
  GET /api/v1/personas/* でフロントエンドに提供
       │
  フロントエンド: ArchetypeDistributionChart / VotingFactorsChart で可視化
```

## 主要設計パターン

| パターン | 適用箇所 | 説明 |
|---------|---------|------|
| オーケストレーター | `prediction_pipeline.py` | AI分析の統合制御・並列管理 |
| リポジトリ | SQLAlchemy ORM | データアクセス抽象化 |
| ファクトリ | `openrouter_client.py` | モデル別クライアント生成 |
| スケジューラー | APScheduler | 定期実行管理 |
| ISR | Next.js `revalidate: 1200` | 20分間隔のキャッシュ更新 |
| Async-First | 全DB/API操作 | SQLAlchemy async + httpx async |
| 並列処理 | `asyncio.gather` | Perplexity/Grok並列呼出 |
| リトライ | tenacity | exponential backoff (最大3回) |

## データベーステーブル概要

全14テーブル:

| テーブル | レコード数 | 用途 |
|---------|-----------|------|
| `parties` | 13 | 政党マスター |
| `districts` | 289 | 小選挙区マスター |
| `candidates` | 1,100+ | 候補者マスター |
| `predictions` | 289 | 最新予測（選挙区ごと） |
| `prediction_history` | N×289 | 予測履歴（バッチごと） |
| `proportional_blocks` | 11 | 比例ブロックマスター |
| `proportional_predictions` | 11×13 | 比例議席配分予測 |
| `news_articles` | N | ニュース記事 |
| `news_polling` | N | 世論調査データ |
| `news_daily_coverage` | N | 日別報道量集計 |
| `seat_prediction_models` | N | 外部予測モデルデータ |
| `youtube_channels` | 10+ | YouTubeチャンネル |
| `youtube_videos` | 20+ | YouTube動画 |
| `youtube_sentiments` | 13 | 政党別感情分析集計 |
| `youtube_daily_stats` | N | 日別YouTube統計 |
