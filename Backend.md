# バックエンド詳細

## 技術構成

- **Python 3.9+** + **FastAPI** (非同期Webフレームワーク)
- **SQLAlchemy 2.0** (async ORM, aiosqlite / asyncpg)
- **Pydantic 2.5** (バリデーション・スキーマ)
- **APScheduler 3.10** (定期実行)
- **httpx** (非同期HTTPクライアント)
- **tenacity** (リトライロジック)

## データモデル

### ER図（概念）

```
parties ──┬── candidates ── districts ── predictions ── prediction_history
          │                     │
          ├── proportional_predictions ── proportional_blocks
          │
          ├── youtube_sentiments
          │        │
          │  youtube_channels ── youtube_videos
          │
          ├── news_polling
          │
          ├── seat_prediction_models
          │
          └── news_articles ── news_daily_coverage
                                    │
                              youtube_daily_stats
```

### テーブル詳細

#### `parties` - 政党マスター（13政党）

| カラム | 型 | 説明 |
|--------|-----|------|
| id | Integer | 主キー |
| name_ja | String | 政党名（日本語） |
| name_short | String | 略称 |
| color | String | テーマカラー（HEX） |
| leader | String | 代表者名 |
| coalition_group | String | 連立グループ |

対応政党: 自民, 立憲, 維新, 国民, 共産, れいわ, 参政, 減税, 保守, 社民, みらい, 諸派, 無所属

#### `districts` - 選挙区マスター（289区）

| カラム | 型 | 説明 |
|--------|-----|------|
| id | Integer | 主キー |
| name | String | 選挙区名（例: "東京1区"） |
| prefecture | String | 都道府県名 |
| prefecture_code | Integer | 都道府県コード（1-47） |
| district_number | Integer | 区番号 |
| registered_voters | Integer | 有権者数 |

#### `candidates` - 候補者（1,100+名）

| カラム | 型 | 説明 |
|--------|-----|------|
| id | Integer | 主キー |
| name | String | 候補者名（実名） |
| party_id | Integer FK | 所属政党 |
| district_id | Integer FK | 選挙区 |
| age | Integer | 年齢 |
| is_incumbent | Boolean | 現職フラグ |
| previous_wins | Integer | 当選回数 |
| dual_candidacy | Boolean | 重複立候補フラグ |

#### `predictions` - 最新予測

| カラム | 型 | 説明 |
|--------|-----|------|
| id | Integer | 主キー |
| district_id | Integer FK | 選挙区 |
| predicted_winner_party_id | Integer FK | 予測当選政党 |
| confidence | String | high / medium / low |
| confidence_score | Float | 0.0 - 1.0 |
| analysis_summary | Text | AI統合分析サマリー |
| news_summary | Text | Perplexity分析結果 |
| sns_summary | Text | Grok分析結果 |
| key_factors | JSON | 判断要因リスト |
| candidate_rankings | JSON | 候補者順位（上位3-5名） |
| batch_id | String | バッチ識別子（タイムスタンプ） |

#### `prediction_history` - 予測履歴

| カラム | 型 | 説明 |
|--------|-----|------|
| id | Integer | 主キー |
| district_id | Integer FK | 選挙区 |
| batch_id | String | バッチ識別子 |
| predicted_winner_party_id | Integer FK | 予測当選政党 |
| confidence_score | Float | 信頼度スコア |
| created_at | DateTime | 予測日時 |

#### `proportional_blocks` - 比例ブロック（11ブロック）

| カラム | 型 | 説明 |
|--------|-----|------|
| id | Integer | 主キー |
| name | String | ブロック名 |
| total_seats | Integer | 総議席数 |
| prefectures | JSON | 所属都道府県リスト |

ブロック: 北海道(8), 東北(13), 北関東(19), 東京(17), 南関東(22), 北陸信越(11), 東海(21), 近畿(28), 中国(11), 四国(6), 九州(20)

#### `proportional_predictions` - 比例議席配分予測

| カラム | 型 | 説明 |
|--------|-----|------|
| block_id | Integer FK | ブロック |
| party_id | Integer FK | 政党 |
| predicted_seats | Integer | 予測議席数 |
| vote_share_estimate | Float | 予測得票率 |

#### YouTube関連テーブル

**`youtube_channels`** - チャンネル

| カラム | 型 | 説明 |
|--------|-----|------|
| channel_id | String PK | YouTubeチャンネルID |
| party_id | Integer FK | 関連政党 |
| channel_name | String | チャンネル名 |
| subscriber_count | Integer | チャンネル登録者数 |
| video_count | Integer | 動画数 |

**`youtube_videos`** - 動画

| カラム | 型 | 説明 |
|--------|-----|------|
| video_id | String PK | 動画ID |
| channel_id | String FK | チャンネル |
| title | String | 動画タイトル |
| view_count | Integer | 再生回数 |
| like_count | Integer | いいね数 |
| comment_count | Integer | コメント数 |
| sentiment_score | Float | 感情スコア (-1.0〜1.0) |
| issue_category | String | 関連争点カテゴリ |
| party_mention | JSON | 言及政党リスト |

**`youtube_sentiments`** - 政党別感情分析集計

| カラム | 型 | 説明 |
|--------|-----|------|
| party_id | Integer FK | 政党 |
| positive_ratio | Float | ポジティブ率 |
| neutral_ratio | Float | 中立率 |
| negative_ratio | Float | ネガティブ率 |
| avg_sentiment | Float | 平均感情スコア |

**`youtube_daily_stats`** - 日別YouTube統計

| カラム | 型 | 説明 |
|--------|-----|------|
| date | Date | 日付 |
| total_videos | Integer | 動画数 |
| total_views | Integer | 総再生回数 |
| avg_sentiment | Float | 平均感情スコア |

#### ニュース関連テーブル

**`news_articles`** - ニュース記事

| カラム | 型 | 説明 |
|--------|-----|------|
| source | String | メディア名 |
| title | String | 記事タイトル |
| published_at | DateTime | 公開日時 |
| page_views | Integer | ページビュー数 |
| party_mention | JSON | 言及政党 |
| tone_score | Float | 論調スコア |

**`news_polling`** - 世論調査

| カラム | 型 | 説明 |
|--------|-----|------|
| survey_source | String | 調査機関 |
| survey_date | Date | 調査日 |
| party_id | Integer FK | 政党 |
| support_rate | Float | 支持率 |

**`news_daily_coverage`** - 日別報道量

| カラム | 型 | 説明 |
|--------|-----|------|
| date | Date | 日付 |
| article_count | Integer | 記事数 |
| avg_tone | Float | 平均論調 |
| top_issue | String | トップ争点 |

**`seat_prediction_models`** - 外部予測モデル

| カラム | 型 | 説明 |
|--------|-----|------|
| model_name | String | モデル名 |
| model_number | Integer | モデル番号 |
| party_id | Integer FK | 政党 |
| smd_seats | Integer | 小選挙区予測議席 |
| pr_seats | Integer | 比例予測議席 |

---

## サービス層

### OpenRouter クライアント (`openrouter_client.py`)

全AIモデルへの統一的なアクセスを提供する共通クライアント。

- エンドポイント: `https://openrouter.ai/api/v1`
- 単一APIキー（`OPENROUTER_API_KEY`）で3モデルにアクセス
- リトライロジック（tenacity: exponential backoff, 最大3回）
- レート制限（30 req/min）

### Perplexity サービス (`perplexity_service.py`)

- モデル: `perplexity/sonar-pro`
- 役割: ニュース・世論調査・地域情勢の分析
- 出力: 各選挙区の最新動向レポート（JSON）

### Grok サービス (`grok_service.py`)

- モデル: `x-ai/grok-3`
- 役割: X (Twitter) 等SNSの世論・感情分析
- 出力: オンライン上の支持動向レポート（JSON）

### Claude サービス (`claude_service.py`)

- モデル: `anthropic/claude-sonnet-4`
- 役割: Perplexity + Grok の結果を統合し最終予測を生成
- 出力: 当選予測、信頼度、分析サマリー、候補者順位

### 予測パイプライン (`prediction_pipeline.py`)

オーケストレーターとして以下を実行:

1. マスターデータのロード（都道府県・選挙区・候補者・政党）
2. バッチID生成（ISO タイムスタンプベース）
3. 都道府県を最大5件並列処理
   - Perplexity と Grok を `asyncio.gather` で並列実行
   - Claude で統合分析（順次実行: Perplexity/Grokの結果に依存）
4. 比例ブロック予測（11ブロック）
5. バッチサマリー生成

---

## スケジューラー

- **APScheduler** による定期実行（FastAPI lifespan hook内で初期化）
- 実行時刻: 毎日 8:00, 12:00, 20:00 (JST)
- 環境変数 `SCHEDULE_HOURS` で変更可能

---

## マスターデータ

`backend/app/data/` に以下のマスターデータを格納:

| ファイル | 内容 | レコード数 |
|---------|------|-----------|
| `parties.json` | 13政党（カラー・代表者・連立グループ） | 13 |
| `prefectures.json` | 47都道府県（選挙区数・地域コード） | 47 |
| `proportional_blocks.json` | 11比例ブロック（議席数・所属都道府県） | 11 |
| `districts_sample.json` | 289選挙区 + 候補者リスト | 289 |
| `candidates.csv` | 実候補者名（日経出典） | 1,100+ |

---

## 設定（環境変数）

| 変数名 | 必須 | デフォルト | 説明 |
|--------|------|-----------|------|
| `DATABASE_URL` | - | `sqlite+aiosqlite:///./election_ai.db` | DB接続文字列 |
| `OPENROUTER_API_KEY` | **必須** | - | OpenRouter APIキー |
| `OPENROUTER_BASE_URL` | - | `https://openrouter.ai/api/v1` | OpenRouterエンドポイント |
| `PERPLEXITY_MODEL` | - | `perplexity/sonar-pro` | ニュース分析モデル |
| `GROK_MODEL` | - | `x-ai/grok-3` | SNS分析モデル |
| `CLAUDE_MODEL` | - | `anthropic/claude-sonnet-4` | 統合分析モデル |
| `PARALLEL_PREFECTURES` | - | `5` | 同時処理都道府県数 |
| `SCHEDULE_HOURS` | - | `8,12,20` | 定期実行時刻 (JST) |
| `API_RATE_LIMIT_PER_MINUTE` | - | `30` | APIレートリミット/分 |
| `MAX_RETRIES` | - | `3` | リトライ回数 |
| `CORS_ORIGINS` | - | `http://localhost:3000,...` | 許可オリジン |

---

## DB初期化フロー

```
FastAPI起動 (lifespan hook)
    │
    ├── テーブル作成 (create_all)
    ├── parties.json → parties テーブル
    ├── proportional_blocks.json → proportional_blocks テーブル
    ├── districts_sample.json → districts + candidates テーブル
    ├── seed_youtube_news.py → youtube_* + news_* テーブル
    └── APScheduler 初期化・ジョブ登録
```
