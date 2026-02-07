# APIリファレンス

## ベースURL

```
http://localhost:8000/api/v1
```

本番環境ではドメインに応じて変更してください。Swagger UIは `/docs` で確認できます。

---

## エンドポイント一覧

### 予測 (Predictions)

#### `GET /predictions/summary`

ダッシュボード用の予測サマリーを返します。

**レスポンス例**:
```json
{
  "total_seats": 465,
  "majority_line": 233,
  "battleground_count": 42,
  "seat_distribution": {
    "LDP": { "district": 180, "proportional": 62, "total": 242 },
    "CDP": { "district": 55, "proportional": 38, "total": 93 }
  },
  "confidence_distribution": {
    "high": 280,
    "medium": 143,
    "low": 42
  },
  "batch_id": "20241027_080000",
  "updated_at": "2024-10-27T08:30:00Z"
}
```

---

#### `GET /predictions/latest`

全選挙区の最新予測を返します。

**クエリパラメータ**:
| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `prefecture` | string | 都道府県でフィルター |
| `party` | string | 予測政党でフィルター |
| `confidence` | string | 信頼度でフィルター (high/medium/low) |

---

#### `GET /predictions/battleground`

信頼度が低い接戦区の一覧を返します。

**クエリパラメータ**:
| パラメータ | 型 | デフォルト | 説明 |
|-----------|-----|-----------|------|
| `limit` | int | 20 | 取得件数 |

---

#### `GET /predictions/district/{district_id}`

特定選挙区の詳細予測を返します。

**パスパラメータ**:
| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `district_id` | int | 選挙区ID |

**レスポンス例**:
```json
{
  "district": {
    "id": 1,
    "name": "北海道1区",
    "prefecture": "北海道",
    "prefecture_code": 1
  },
  "prediction": {
    "predicted_party": "LDP",
    "confidence": "medium",
    "confidence_score": 0.62,
    "analysis_summary": "...",
    "news_summary": "...",
    "sns_summary": "...",
    "key_factors": ["現職の知名度", "野党共闘の有無"],
    "candidate_rankings": [
      { "rank": 1, "name": "候補A", "party": "LDP", "score": 0.62 },
      { "rank": 2, "name": "候補B", "party": "CDP", "score": 0.35 }
    ]
  },
  "candidates": [...],
  "history": [...]
}
```

---

#### `GET /predictions/district/{district_id}/history`

特定選挙区の予測履歴を返します。

---

#### `GET /predictions/prefecture/{prefecture_code}`

都道府県別の予測一覧を返します。

---

### 選挙区 (Districts)

#### `GET /districts`

全選挙区の一覧を返します。

**クエリパラメータ**:
| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `prefecture` | string | 都道府県でフィルター |

---

#### `GET /districts/map-summary`

地図表示用の都道府県別集計データを返します。

**レスポンス例**:
```json
[
  {
    "prefecture_code": 13,
    "prefecture": "東京都",
    "total_districts": 30,
    "candidates": 120,
    "leading_party_id": 1,
    "leading_party_name": "自由民主党",
    "battleground_count": 8
  }
]
```

---

#### `GET /districts/{district_id}`

選挙区の詳細情報（候補者リスト含む）を返します。

---

#### `GET /districts/prefecture/{prefecture_code}`

都道府県コードで選挙区を取得します。

---

### 比例代表 (Proportional)

#### `GET /proportional/blocks`

比例ブロック別の議席予測を返します。

**レスポンス例**:
```json
{
  "blocks": [
    {
      "id": 1,
      "name": "北海道ブロック",
      "total_seats": 8,
      "seat_distribution": {
        "LDP": 3, "CDP": 2, "Ishin": 1, "JCP": 1, "Reiwa": 1
      }
    }
  ],
  "total": {
    "LDP": 62, "CDP": 38
  }
}
```

---

#### `GET /proportional/blocks/{block_id}`

特定ブロックの詳細を返します。

---

### YouTube分析

#### `GET /youtube/summary`

YouTube分析の集計データを返します。

**レスポンス例**:
```json
{
  "total_channels": 12,
  "total_videos": 85,
  "total_views": 1250000,
  "avg_sentiment": 0.15,
  "channels": [...],
  "sentiments": [...],
  "daily_stats": [...]
}
```

---

#### `GET /youtube/channels`

政党関連YouTubeチャンネル一覧を返します。

---

#### `GET /youtube/videos`

YouTube動画一覧を返します。

**クエリパラメータ**:
| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `party` | string | 政党でフィルター |

---

#### `GET /youtube/sentiments`

政党別の感情分析結果を返します。

---

#### `GET /youtube/daily`

日別のYouTube統計データを返します。

---

### ニュース・世論調査 (News)

#### `GET /news/summary`

ニュース関連の集計データを返します。

**レスポンス例**:
```json
{
  "total_articles": 350,
  "articles": [...],
  "polling": [...],
  "daily_coverage": [...],
  "source_breakdown": {
    "NHK": 45, "朝日新聞": 38, "読売新聞": 42
  }
}
```

---

#### `GET /news/articles`

ニュース記事一覧を返します（ページネーション対応）。

---

#### `GET /news/polling`

世論調査データを返します。

---

#### `GET /news/daily-coverage`

日別の報道量・論調データを返します。

---

#### `GET /news/model-comparison`

外部予測モデルとの比較データを返します。

**レスポンス例**:
```json
[
  {
    "model_name": "Model A",
    "model_number": 1,
    "predictions": [
      { "party": "LDP", "smd_seats": 185, "pr_seats": 60, "total": 245 },
      { "party": "CDP", "smd_seats": 50, "pr_seats": 35, "total": 85 }
    ]
  }
]
```

---

### ペルソナ (Personas)

#### `GET /personas/summary`

有権者ペルソナの全国集計データを返します。

**レスポンス例**:
```json
{
  "total_archetypes": 12,
  "national_distribution": [
    { "id": "urban_young", "name_ja": "都市部若年労働者", "percentage": 12.5 },
    { "id": "suburban_family", "name_ja": "郊外ファミリー", "percentage": 15.2 }
  ],
  "top_issues": ["経済・景気", "社会保障", "子育て・教育"],
  "demographics": [...]
}
```

---

#### `GET /personas/demographics`

都道府県別の人口統計データを返します。

---

#### `GET /personas/political`

都道府県別の政治傾向データを返します。

---

#### `GET /personas/prefecture/{prefecture_code}`

特定都道府県の詳細ペルソナデータを返します。

---

### プロンプト (Prompts)

#### `GET /prompts`

現在使用中のAIプロンプトテンプレート一覧を返します。

---

### ヘルスチェック

#### `GET /health`

サーバーの稼働状態を確認します。

**レスポンス**:
```json
{
  "status": "healthy",
  "database": "connected",
  "version": "0.1.0"
}
```

---

## エラーレスポンス

```json
{
  "detail": "エラーメッセージ"
}
```

| ステータスコード | 説明 |
|----------------|------|
| 400 | リクエスト不正 |
| 404 | リソースが見つからない |
| 422 | バリデーションエラー |
| 429 | レートリミット超過 |
| 500 | サーバー内部エラー |

---

## 認証

現在の実装では認証は不要です。OpenRouter APIキーはバックエンド側でのみ使用されます。

## レート制限

- バックエンド → OpenRouter: 30リクエスト/分（`API_RATE_LIMIT_PER_MINUTE`）
- フロントエンド → バックエンド: 制限なし（ISRキャッシュで緩和）
