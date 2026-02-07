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
    "prefecture": "北海道"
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

### 選挙区 (Districts)

#### `GET /districts`

全選挙区の一覧を返します。

**クエリパラメータ**:
| パラメータ | 型 | 説明 |
|-----------|-----|------|
| `prefecture` | string | 都道府県でフィルター |

---

### 比例代表 (Proportional)

#### `GET /proportional/blocks`

比例ブロック別の議席予測を返します。

**レスポンス例**:
```json
{
  "blocks": [
    {
      "name": "北海道ブロック",
      "total_seats": 8,
      "seat_distribution": {
        "LDP": 3,
        "CDP": 2,
        "Ishin": 1,
        "JCP": 1,
        "Reiwa": 1
      }
    }
  ],
  "total": {
    "LDP": 62,
    "CDP": 38
  }
}
```

---

### プロンプト (Prompts)

#### `GET /prompts`

現在使用中のAIプロンプト一覧を返します。

---

### ヘルスチェック

#### `GET /health`

サーバーの稼働状態を確認します。

**レスポンス**:
```json
{
  "status": "healthy",
  "database": "connected",
  "version": "1.0.0"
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
| 500 | サーバー内部エラー |
