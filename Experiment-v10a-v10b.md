# 実験概要: v10a / v10b（人口統計ペルソナ + LLM投票）

## v10a / v10b の位置づけ

Phase 3 のキャリブレーション付きLLM実験群の最新世代。
15アーキタイプベースのペルソナ生成を廃止し、国勢調査の人口統計データから直接ペルソナを生成する方式に移行。

| 実験 | 特徴 | 目的 |
|------|------|------|
| **v10a** | 人口統計ペルソナ + LLM投票（記憶なし） | ベースライン |
| **v10b** | 人口統計ペルソナ + 4層メモリ付きLLM投票 | メモリ効果の検証 |

---

## 共通: 3ステージパイプライン

```
全ペルソナ (100人/選挙区)
    │
    ▼
[Stage 1] ルールベース投票率判定
  年齢 × 学歴 × 所得 × 産業 × 都市化 × 天候修正
    │
    ├─ 投票する → voting_personas
    └─ 棄権する → abstaining_decisions（理由付き）
    │
    ▼
[Stage 2] LLM投票先決定（投票者のみ）
  バッチ処理（15人/API call）
  キャリブレーション付きプロンプト
    │ v10a: CALIBRATED_SYSTEM_PROMPT
    │ v10b: MEMORY_SYSTEM_PROMPT + 記憶コンテキスト
    │
    ▼
[Stage 3] 事後キャリブレーション
  過去の支持率分布 vs LLM予測の乖離を補正
  strength=0.3（デフォルト）
    │
    ▼
[集計] 小選挙区 + 比例代表（ドント式）→ 議席配分
```

## 人口統計ペルソナ（v10共通）

15アーキタイプの代わりに、選挙区CSVの人口統計データから直接サンプリング:

| 属性 | データソース |
|------|------------|
| 年齢 | 6区分の年齢分布（18-29, 30-39, ..., 70+） |
| 性別 | 男性比率 |
| 産業 | 第一次/第二次/第三次産業比率 |
| 世帯 | 単身/夫婦/核家族/三世代/その他 |
| 所得 | 低/中/高（選挙区の所得水準から確率分布） |
| 学歴 | 高卒以下/専門卒/大卒以上（大卒率から算出） |
| 都市化 | 大都市/中核市/地方都市/農村部 |

### 投票確率の算出

```
基礎投票率（年齢別）:
  18-29歳: 0.35 | 30-39歳: 0.50 | 40-49歳: 0.55
  50-59歳: 0.60 | 60-69歳: 0.70 | 70-74歳: 0.75 | 75歳+: 0.65

修正項:
  大卒以上: +0.05 | 低所得: -0.10 | 高所得: +0.05
  第一次産業: +0.05 | 大都市: -0.03
  天候修正: -0.15 〜 +0.03（WeatherServiceから取得）
```

---

## v10a: 記憶なし（ベースライン）

### 特徴
- Stage 2のLLMプロンプトに `CALIBRATED_SYSTEM_PROMPT` を使用
- 記憶コンテキストの注入なし
- 純粋にペルソナ属性と選挙区情報のみでLLMが投票先を判断

### CLI使用法

```bash
# パイロット（10選挙区）
python scripts/run_v10a_demographic.py --mode pilot --seed 42

# 全289選挙区
python scripts/run_v10a_demographic.py --mode all --seed 42

# キャリブレーションなし
python scripts/run_v10a_demographic.py --mode pilot --seed 42 --no-calibration

# 天気プロバイダー指定
python scripts/run_v10a_demographic.py --mode pilot --weather-provider open-meteo
```

### CLIパラメータ

| 引数 | 型 | デフォルト | 説明 |
|------|---|---------|------|
| `--mode` | choice | pilot | `pilot`（10区）/ `all`（289区） |
| `--seed` | int | 42 | 乱数シード |
| `--personas` | int | 100 | 選挙区あたりのペルソナ数 |
| `--model` | str | (DEFAULT_MODEL) | LLMモデル（OpenRouter経由） |
| `--temperature` | float | 0.7 | LLM温度パラメータ |
| `--batch-size` | int | 15 | バッチあたりのペルソナ数 |
| `--concurrency` | int | 3 | 選挙区内の並列LLMリクエスト数 |
| `--no-calibration` | flag | - | Stage 3キャリブレーションを無効化 |
| `--calibration-strength` | float | 0.3 | キャリブレーション強度（0.0-1.0） |
| `--max-district-concurrency` | int | 20 | 並列実行する選挙区数 |
| `--max-api-concurrency` | int | 10 | グローバルAPI同時呼び出し数 |
| `--weather-provider` | choice | open-meteo | `open-meteo`/`openweathermap`/`static` |

### パイロット結果（v10a_demographic_pilot）

| 指標 | 値 |
|------|---|
| 投票率 | 49.9% |
| 実行時間 | 約84秒（10選挙区） |
| モデル | Claude Sonnet 4 |
| バリデーション | PASSED |

| 政党 | SMD議席 |
|------|--------|
| 自民党 (LDP) | 4 |
| 中道改革連合 (Chudo) | 3 |
| 日本共産党 (JCP) | 2 |
| 維新 (Ishin) | 1 |

---

## v10b: 4層メモリ付き

### 特徴
- Stage 2に `MEMORY_SYSTEM_PROMPT`（記憶指示付き拡張システムプロンプト）を使用
- 4層の記憶コンテキストをプロンプトに注入
- SQLiteベースの永続メモリDB（実行間でデータ蓄積）

### メモリアーキテクチャ

```
┌────────────────────────────────────────────────────┐
│                 Memory Layers                       │
│                                                    │
│  Layer 1: 実選挙記憶                                │
│    2021衆院選 / 2022参院選 / 2024衆院選 / 2025参院選   │
│    → past_elections.json から読み込み                 │
│                                                    │
│  Layer 2: 経済状況記憶                               │
│    GDP成長率 / CPI / 失業率 / 実質賃金 / 日経平均     │
│    → economic_context.json から読み込み              │
│                                                    │
│  Layer 3: エピソード記憶（SQLite）                    │
│    過去のシミュレーション結果                          │
│    → 実行ごとに蓄積                                  │
│                                                    │
│  Layer 4: キャリブレーション記憶（SQLite）             │
│    LLMバイアス補正シグナル                            │
│    → 政党別の過剰/過少予測パターン                     │
└────────────────────────────────────────────────────┘
         │
         ▼
  build_memory_augmented_prompt()
  → "## タスク" の前に記憶コンテキストを挿入
```

### メモリDBスキーマ（SQLite: `memory/agent_memory.db`）

**episodes テーブル:**

| カラム | 型 | 説明 |
|--------|---|------|
| experiment_id | TEXT | 実験ID |
| district_id | TEXT | 選挙区ID |
| timestamp | TEXT | 実行日時 |
| turnout_rate | REAL | 投票率 |
| winner_party | TEXT | 当選政党 |
| party_vote_shares | TEXT (JSON) | 政党別得票率 |

**calibration_signals テーブル:**

| カラム | 型 | 説明 |
|--------|---|------|
| district_id | TEXT | 選挙区ID |
| party_id | TEXT | 政党ID |
| target_share | REAL | 目標得票率 |
| predicted_share | REAL | LLM予測得票率 |
| correction_needed | REAL | 必要な補正量 |

**trends テーブル:**

| カラム | 型 | 説明 |
|--------|---|------|
| district_id | TEXT | 選挙区ID |
| party_id | TEXT | 政党ID |
| avg_vote_share | REAL | 平均得票率 |
| stddev_vote_share | REAL | 標準偏差 |
| trend_direction | TEXT | increasing/decreasing/stable |

### CLI使用法

```bash
# 初回実行（実選挙記憶のみ使用）
python scripts/run_v10b_memory.py --mode pilot --seed 42

# 2回目以降（蓄積されたエピソード＋キャリブレーション記憶も使用）
python scripts/run_v10b_memory.py --mode pilot --seed 43

# メモリリセット
python scripts/run_v10b_memory.py --reset-memory

# 全289選挙区
python scripts/run_v10b_memory.py --mode all --seed 42
```

### パイロット結果（v10b_memory_pilot）

| 指標 | 値 |
|------|---|
| 投票率 | 54.8% |
| 実行時間 | 約737秒（10選挙区） |
| モデル | Claude Sonnet 4 |
| メモリ層 | 4層 |
| バリデーション | PASSED |

| 政党 | SMD議席 |
|------|--------|
| 自民党 (LDP) | 4 |
| 中道改革連合 (Chudo) | 3 |
| 維新 (Ishin) | 2 |
| 国民民主党 (DPFP) | 1 |

---

## v10a vs v10b 比較

| 項目 | v10a | v10b |
|------|------|------|
| ペルソナ生成 | 人口統計 | 人口統計（同一） |
| Stage 1 (投票率) | ルールベース | ルールベース（同一） |
| Stage 2 (LLM) | キャリブレーションプロンプト | メモリ付きプロンプト |
| Stage 3 (補正) | 事後キャリブレーション | 事後キャリブレーション（同一） |
| 外部コンテキスト | 天気のみ | 天気 + 過去選挙 + 経済指標 |
| メモリDB | なし | SQLite 3テーブル |
| 投票率 | 49.9% | 54.8% |
| 実行時間 (10区) | ~84秒 | ~737秒 |
| LDP議席 (10区) | 4 | 4 |
| 議席多様性 | JCP 2議席 | DPFP 1議席（より現実的） |

### 主な差異の考察

- **投票率**: v10bは記憶コンテキストにより投票行動の文脈が豊かになり、投票率がやや高い
- **実行時間**: メモリコンテキストの構築・注入により約8.8倍遅い
- **議席分布**: v10bはDPFP（国民民主党）が議席獲得し、より多様な分布を実現

---

## パイロット選挙区（10区）

v10a/v10b共通で、多様性を確保するために以下の10選挙区を選定:

| 選挙区ID | 名称 | 選定理由 |
|----------|------|---------|
| `13_1` | 東京1区 | 都市・野党優勢 |
| `01_11` | 北海道11区 | 農村・自民優勢 |
| `27_1` | 大阪1区 | 維新地盤 |
| `47_1` | 沖縄1区 | 独自政治 |
| `23_1` | 愛知1区 | 都市・接戦 |
| `05_1` | 秋田1区 | 農村・高齢化 |
| `14_1` | 神奈川1区 | 都市・接戦 |
| `26_1` | 京都1区 | 共産一定勢力 |
| `40_1` | 福岡1区 | 都市・保守 |
| `32_1` | 島根1区 | 農村・保守 |

---

## 出力ファイル構成

結果は `results/experiments/{experiment_id}/` に保存される。

| ファイル | 内容 |
|---------|------|
| `metadata.json` | 実験パラメータ、方法論、天気データ、結果サマリ |
| `summary.json` | 全体集約（投票率、議席配分） |
| `district_results.csv` | 選挙区別結果（当選者、得票数、マージン） |
| `proportional_results.csv` | 比例ブロック別の政党配分 |
| `persona_decisions.json` | 全ペルソナの投票判断と理由（大容量） |
| `validation_report.json` | 6項目のバリデーションチェック |

### バリデーション項目

| チェック | 正常範囲 |
|---------|---------|
| 全国投票率 | 35-70% |
| 選挙区投票率の異常値 | 正常範囲内 |
| 当選者得票の正当性 | 正常 |
| LDP議席数 (SMD) | 1-8（10区の場合） |
| LDP比例得票率 | 15-50% |
| 棄権率 | 30-65% |

---

## 関連ページ

- [[天気API統合|Weather-API-Integration]] - WeatherServiceの技術詳細
- [[実験バージョン管理|Experiment-Versioning]] - 全実験の設計・比較
- [[実験結果サマリー|Experiment-Results]] - 全実験の結果分析
- [[データ・ペルソナ|Data-and-Personas]] - ペルソナモデルの詳細
