# バックエンド詳細

## 技術構成

- **Python 3.12** + **FastAPI** (非同期Webフレームワーク)
- **SQLAlchemy 2.0** (async ORM)
- **Pydantic** (バリデーション・スキーマ)
- **APScheduler** (定期実行)
- **httpx** (非同期HTTPクライアント)
- **tenacity** (リトライロジック)

## データモデル

### ER図（概念）

```
parties ──┐
          ├── candidates ── districts ── predictions
          │                      │           │
          │                      │     prediction_history
          │                      │
          └── proportional_predictions ── proportional_blocks
```

### テーブル詳細

#### `districts` - 選挙区マスター
| カラム | 型 | 説明 |
|--------|-----|------|
| id | Integer | 主キー |
| name | String | 選挙区名（例: "東京1区"） |
| prefecture | String | 都道府県名 |
| district_number | Integer | 区番号 |

#### `candidates` - 候補者
| カラム | 型 | 説明 |
|--------|-----|------|
| id | Integer | 主キー |
| name | String | 候補者名 |
| party_id | Integer | 所属政党FK |
| district_id | Integer | 選挙区FK |
| is_incumbent | Boolean | 現職フラグ |
| is_dual_candidacy | Boolean | 重複立候補フラグ |

#### `predictions` - 最新予測
| カラム | 型 | 説明 |
|--------|-----|------|
| id | Integer | 主キー |
| district_id | Integer | 選挙区FK |
| predicted_party_id | Integer | 予測当選政党FK |
| confidence | String | high / medium / low |
| confidence_score | Float | 0.0 - 1.0 |
| analysis_summary | Text | AI統合分析 |
| news_summary | Text | Perplexity分析結果 |
| sns_summary | Text | Grok分析結果 |
| key_factors | JSON | 判断要因リスト |
| candidate_rankings | JSON | 候補者順位（上位3-5名） |
| batch_id | String | バッチ識別子 |

#### `parties` - 政党マスター（13政党）

主要政党: 自民、中道、維新、国民、共産、れいわ、参政、減ゆ、保守、社民、みらい、諸派、無所属

#### `proportional_blocks` - 比例ブロック（11ブロック）

北海道、東北、北関東、東京、南関東、北陸信越、東海、近畿、中国、四国、九州（計176議席）

## サービス層

### OpenRouter クライアント (`openrouter_client.py`)

全AIモデルへの統一的なアクセスを提供する共通クライアント。

- OpenRouter APIエンドポイント: `https://openrouter.ai/api/v1`
- 単一のAPIキーで複数モデルにアクセス
- リトライロジック（exponential backoff）内蔵

### Perplexity サービス (`perplexity_service.py`)

- モデル: `perplexity/sonar-pro`
- 役割: ニュース・世論調査・地域情勢の分析
- 出力: 各選挙区の最新動向レポート

### Grok サービス (`grok_service.py`)

- モデル: `x-ai/grok-3`
- 役割: X (Twitter) 等SNSの世論・感情分析
- 出力: オンライン上の支持動向レポート

### Claude サービス (`claude_service.py`)

- モデル: `anthropic/claude-sonnet-4`
- 役割: Perplexity + Grok の結果を統合し最終予測を生成
- 出力: 当選予測、信頼度、分析サマリー、候補者順位

### 予測パイプライン (`prediction_pipeline.py`)

全体のオーケストレーターとして以下を実行:

1. マスターデータのロード（都道府県・選挙区・候補者・政党）
2. バッチID生成（タイムスタンプベース）
3. 都道府県を最大5件並列処理
   - Perplexity と Grok を並列実行 (`asyncio.gather`)
   - Claude で統合分析（順次実行）
4. 比例ブロック予測（11ブロック）
5. バッチサマリー生成

## スケジューラー

- **APScheduler** による定期実行
- 実行時刻: 毎日 8:00, 12:00, 20:00 (JST)
- 環境変数 `SCHEDULE_HOURS` で変更可能

## 設定

主要な環境変数:

| 変数名 | デフォルト値 | 説明 |
|--------|-------------|------|
| `DATABASE_URL` | `sqlite+aiosqlite:///./election_ai.db` | DB接続文字列 |
| `OPENROUTER_API_KEY` | (必須) | OpenRouter APIキー |
| `PERPLEXITY_MODEL` | `perplexity/sonar-pro` | ニュース分析モデル |
| `GROK_MODEL` | `x-ai/grok-3` | SNS分析モデル |
| `CLAUDE_MODEL` | `anthropic/claude-sonnet-4` | 統合分析モデル |
| `PARALLEL_PREFECTURES` | `5` | 同時処理都道府県数 |
| `SCHEDULE_HOURS` | `8,12,20` | 定期実行時刻 (JST) |
| `API_RATE_LIMIT_PER_MINUTE` | `30` | APIレートリミット |
| `MAX_RETRIES` | `3` | リトライ回数 |
