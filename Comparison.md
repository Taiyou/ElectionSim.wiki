# 実績比較（Simulation vs Actual）

## 概要

シミュレーション実験の予測精度を **実際の選挙結果** と比較・評価する機能です。

- 複数の実験（v4a, v5a, v7a, v8a 等）を一括で実績と比較し、どの手法が最も正確だったかをランキング表示
- 選挙区ごとの当選政党一致/不一致を視覚的に確認
- 7 つの定量的精度指標でモデルの強み・弱みを分析

**フロントエンドパス**: `/comparison`

---

## 比較指標

| 指標 | フィールド名 | 説明 | 良い値の目安 |
|------|-------------|------|-------------|
| 当選政党一致率 | `winner_match_rate` | 各選挙区の当選政党が予測と一致した割合 | 60%以上 |
| 議席数 MAE | `seat_mae` | 政党別議席数の平均絶対誤差 | 2.0 以下 |
| 投票率相関 | `turnout_correlation` | 選挙区別投票率の Pearson 相関係数 | 0.5 以上 |
| 接戦区精度 | `battleground_accuracy` | 得票差下位 25% の選挙区での一致率 | 50%以上 |
| 投票率差 | `turnout_diff` | 全国平均投票率の絶対差 | 5%以下 |
| 得票差相関 | `margin_correlation` | 選挙区別得票差の Pearson 相関係数 | 0.3 以上 |
| 政権予測正否 | `government_prediction_correct` | 与党（自公）過半数予測の正否 | `true` |

> **注意**: 現在パイロット実験は 10 選挙区のみです。n=10 では相関係数の統計的信頼性が低いため、解釈には注意が必要です。政権予測正否は 50 選挙区以上の場合のみ算出されます。

---

## API エンドポイント

### `GET /simulation/actual-results`

実選挙結果が投入済みかどうかを確認し、データを返します。

**レスポンス例（データあり）**:
```json
{
  "available": true,
  "election_date": "2026-02-08",
  "source": "NHK",
  "national_turnout_rate": 0.523,
  "party_total_seats": {
    "ldp": { "district": 120, "proportional": 55, "total": 175 }
  },
  "district_count": 289
}
```

**レスポンス例（データなし）**:
```json
{
  "available": false,
  "election_date": null,
  "source": null,
  "national_turnout_rate": null,
  "party_total_seats": null,
  "district_count": 0
}
```

---

### `POST /simulation/compare`

2 つの実験を比較、または実験と実選挙結果を比較します。

**リクエスト**:
```json
{
  "experiment_a": "v8a_20260208_141946_seed42",
  "experiment_b": "actual"
}
```

`experiment_b` に `"actual"` を指定すると実選挙結果との比較になります。

**レスポンス例**:
```json
{
  "experiment_a": "v8a_20260208_141946_seed42",
  "experiment_b": "actual",
  "common_districts": 10,
  "winner_match_rate": 0.7,
  "seat_diff": {
    "ldp": { "a": 5, "b": 4, "diff": 1 },
    "chudo": { "a": 3, "b": 4, "diff": -1 }
  },
  "seat_mae": 1.0,
  "turnout_correlation": 0.65,
  "battleground_accuracy": 0.5,
  "turnout_diff": 0.032,
  "margin_correlation": 0.45,
  "government_prediction_correct": null,
  "district_comparisons": [
    {
      "district_id": "13_1",
      "district_name": "東京1区",
      "party_a": "ldp",
      "party_b": "ldp",
      "match": true
    }
  ]
}
```

---

### `POST /simulation/compare-batch`

複数の実験を一括で実選挙結果と比較します。

**リクエスト**:
```json
{
  "experiment_ids": [
    "v8a_20260208_141946_seed42",
    "v4a_20260208_105645_seed42",
    "v5a_20260208_123916_seed42"
  ]
}
```

**レスポンス**:
```json
{
  "comparisons": [
    { "experiment_a": "v8a_...", "experiment_b": "actual", "winner_match_rate": 0.7, ... },
    { "experiment_a": "v4a_...", "experiment_b": "actual", "winner_match_rate": 0.6, ... },
    { "experiment_a": "v5a_...", "experiment_b": "actual", "winner_match_rate": 0.5, ... }
  ]
}
```

---

## 実選挙結果の投入方法

既存スクリプト `scripts/load_actual_results.py` を使用してデータを投入します。

### 簡易モード（速報値のみ）

投票率と政党別議席数だけを入力します。

```bash
python scripts/load_actual_results.py --summary-only \
    --turnout 0.523 \
    --seats "ldp:120,chudo:80,ishin:40,jcp:10,dpfp:8,reiwa:5,sansei:3"
```

### CSV 投入（選挙区別データ）

シミュレーション出力と同じフォーマットの CSV を使用します。

```bash
python scripts/load_actual_results.py --csv actual_district_results.csv
```

**CSV フォーマット**:
```
district_id,district_name,winner,winner_party,winner_votes,runner_up,runner_up_party,runner_up_votes,margin,turnout_rate
13_1,東京1区,候補A,ldp,85000,候補B,chudo,72000,13000,0.55
01_11,北海道11区,候補C,chudo,62000,候補D,ldp,58000,4000,0.48
```

| カラム | 必須 | 説明 |
|--------|------|------|
| `district_id` | ✓ | 選挙区ID（`{都道府県コード}_{区番号}`） |
| `district_name` | | 選挙区名 |
| `winner` | | 当選者名 |
| `winner_party` | ✓ | 当選者の政党ID |
| `winner_votes` | | 当選者得票数 |
| `runner_up` | | 次点候補者名 |
| `runner_up_party` | | 次点候補者の政党ID |
| `runner_up_votes` | | 次点得票数 |
| `margin` | | 得票差 |
| `turnout_rate` | ✓ | 投票率（0.0〜1.0） |

### JSON 投入（全体集計データ）

```bash
python scripts/load_actual_results.py --json actual_summary.json
```

**JSON フォーマット**:
```json
{
  "election_date": "2026-02-08",
  "source": "NHK",
  "national_turnout_rate": 0.523,
  "party_total_seats": {
    "ldp": { "district": 120, "proportional": 55, "total": 175 },
    "chudo": { "district": 80, "proportional": 40, "total": 120 }
  }
}
```

### CSV + JSON 同時投入

```bash
python scripts/load_actual_results.py \
    --csv actual_district_results.csv \
    --json actual_summary.json
```

投入後の保存先: `results/experiments/actual/`

---

## フロントエンド画面構成

`/comparison` ページは以下のセクションで構成されています。

### 1. 実績データ状態バナー

- **緑バナー**: 実選挙結果が投入済み（選挙日・出典・選挙区数・投票率を表示）
- **黄バナー**: 未投入（投入コマンドを案内）

### 2. 実験セレクター

保存済みの全実験をチェックボックスで複数選択可能。実験ID・説明・タグを表示。

### 3. 精度スコアカード

5 つの主要指標を大きなカードで表示。緑（良好）/赤（要改善）でカラーコーディング。

### 4. 議席数比較チャート

Recharts のグループ棒グラフ。政党ごとにシミュレーション結果（青）と実績（オレンジ）を並べて表示。

### 5. 選挙区別比較テーブル

選挙区ごとに予測政党と実績政党を政党カラーバッジで表示。一致は ✓（緑）、不一致は ✗（赤）で強調。不一致行は赤背景。

### 6. 実験ランキング（複数選択時）

複数実験を選択した場合、一致率・MAE・相関・接戦区精度で一覧ランキング。最高スコアは緑色ハイライト。

---

## 政党IDマッピング

CSV/JSON で使用する政党IDは以下の通りです。

| 政党ID | 政党名 |
|--------|--------|
| `ldp` | 自由民主党 |
| `chudo` | 中道改革連合 |
| `ishin` | 日本維新の会 |
| `dpfp` | 国民民主党 |
| `jcp` | 日本共産党 |
| `reiwa` | れいわ新選組 |
| `sansei` | 参政党 |
| `komei` | 公明党 |
| `genzei` | 減税日本 |
| `hoshuto` | 日本保守党 |
| `shamin` | 社会民主党 |
| `independent` | 無所属 |

---

## ワークフロー

```
選挙結果判明
  │
  ├── 速報: python scripts/load_actual_results.py --summary-only ...
  │
  ├── 詳細: python scripts/load_actual_results.py --csv ... --json ...
  │
  └── ブラウザで /comparison を開く
        │
        ├── 実験を選択 → 「比較実行」
        │
        ├── 精度スコアカードで全体評価
        │
        ├── 議席数チャートで政党別の過不足を確認
        │
        ├── 選挙区テーブルで不一致箇所を特定
        │
        └── 複数実験のランキングで最適手法を特定
```

---

## 実装ファイル一覧

### バックエンド

| ファイル | 役割 |
|---------|------|
| `backend/app/services/experiment_comparison.py` | 比較ロジック（7 指標の算出） |
| `backend/app/schemas/simulation.py` | Pydantic スキーマ定義 |
| `backend/app/api/simulation.py` | API エンドポイント |
| `backend/app/services/experiment_manager.py` | 実験・実績データの読み書き |
| `scripts/load_actual_results.py` | 実績データ投入 CLI |

### フロントエンド

| ファイル | 役割 |
|---------|------|
| `frontend/src/app/comparison/page.tsx` | 比較ページ本体 |
| `frontend/src/components/charts/SeatComparisonChart.tsx` | 議席数比較チャート |
| `frontend/src/components/charts/AccuracyScorecard.tsx` | 精度スコアカード |
| `frontend/src/components/charts/DistrictComparisonTable.tsx` | 選挙区別比較テーブル |
| `frontend/src/components/charts/ExperimentRankingTable.tsx` | 実験ランキング |
| `frontend/src/types/index.ts` | TypeScript 型定義 |
| `frontend/src/lib/api-client.ts` | API クライアント関数 |
