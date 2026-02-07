# 実験バージョン管理

シミュレーション実験をバージョン管理し、パラメータ変更の影響追跡と実選挙結果（2026/2/8）との比較を可能にするシステム。

## 概要

実験を実行するたびに、結果・パラメータ・設定ファイルのスナップショットがタイムスタンプ付きディレクトリに自動保存される。異なる条件での実験を後から比較でき、選挙当日には実結果との精度検証が可能。

## ディレクトリ構造

```
results/
  experiments/
    sim_20260208_025721_seed42/         # 実験ディレクトリ
      metadata.json                     # 実験メタデータ（パラメータ・設定・結果サマリ）
      district_results.csv              # 選挙区別結果
      proportional_results.csv          # 比例代表結果
      summary.json                      # 全体サマリ
      config_snapshot/                  # 実験時点の設定ファイル凍結コピー
        persona_config.json
        manifesto_policies.json
      validation_report.json            # バリデーション結果
    sim_20260208_025734_seed99/
      ...
    actual/                             # 実選挙結果（選挙当日に投入）
      actual_results.json
      district_results.csv
```

**実験ID命名規則**: `sim_{YYYYMMDD}_{HHMMSS}_seed{N}`

## CLIコマンド

### 実験実行

```bash
# パイロット実行（10選挙区）
python scripts/run_experiment.py --mode pilot --seed 42 --description "ベースライン"

# 別シードで再実行
python scripts/run_experiment.py --mode pilot --seed 99 --description "シード変更テスト"

# ペルソナ数を変更して実行
python scripts/run_experiment.py --mode pilot --seed 42 --personas 200 --description "ペルソナ200人"

# 全289選挙区で本番実行
python scripts/run_experiment.py --mode all --seed 42 --description "本番予測 v1"

# タグ付き実行
python scripts/run_experiment.py --mode pilot --seed 42 --tags "baseline,weather-test" --description "天候修正テスト"
```

### 実験一覧・詳細

```bash
# 保存済み実験の一覧表示
python scripts/run_experiment.py --list

# 特定実験の詳細表示
python scripts/run_experiment.py --show sim_20260208_025721_seed42
```

### 実験間比較

```bash
# 2つの実験を比較
python scripts/run_experiment.py --compare sim_20260208_025721_seed42 sim_20260208_025734_seed99
```

出力例:
```
============================================================
実験比較レポート
============================================================
  実験A: sim_20260208_025721_seed42
  実験B: sim_20260208_025734_seed99
  共通選挙区数: 10

--- 主要指標 ---
  当選政党一致率: 80.0%
  議席数MAE: 0.5
  投票率相関: 0.554
  接戦区精度: 100.0%

--- 政党別議席数 ---
  政党             A     B    差分
  chudo          2     3    -1
  jcp            1     0    +1
  ishin          2     2    +0
  ldp            5     5    +0

--- 不一致選挙区 (2件) ---
  東京都1区: ldp (A) vs chudo (B)
  沖縄県1区: jcp (A) vs ldp (B)
============================================================
```

### 実選挙結果との比較

```bash
# 実選挙結果を投入（CSVファイル）
python scripts/load_actual_results.py --csv actual_district_results.csv

# 実選挙結果を投入（JSONファイル）
python scripts/load_actual_results.py --json actual_results.json

# 簡易モード（議席数・投票率のみ）
python scripts/load_actual_results.py --summary-only --turnout 0.523 --seats "ldp:120,chudo:80,ishin:40"

# 特定実験と実選挙結果を比較
python scripts/run_experiment.py --compare-actual sim_20260208_025721_seed42

# 全実験を一括比較
python scripts/run_experiment.py --compare-all-actual
```

## メタデータスキーマ

各実験の `metadata.json` には以下が記録される:

| フィールド | 内容 |
|-----------|------|
| `experiment_id` | 一意な実験ID |
| `created_at` | 実行日時（JST） |
| `duration_seconds` | 実行時間 |
| `description` | 実験の説明 |
| `tags` | タグリスト |
| `parameters.seed` | 乱数シード |
| `parameters.personas_per_district` | 選挙区あたりのペルソナ数 |
| `parameters.model` | 使用LLMモデル |
| `parameters.mode` | 実行モード（pilot/all） |
| `parameters.district_ids` | 対象選挙区リスト |
| `config_versions.persona_config_hash` | persona_config.json のSHA256ハッシュ |
| `config_versions.manifesto_policies_hash` | manifesto_policies.json のSHA256ハッシュ |
| `config_versions.factor_weights` | 投票決定要因の重み（6要因） |
| `results_summary.national_turnout_rate` | 全国投票率 |
| `results_summary.smd_seats` | 政党別議席数 |
| `results_summary.validation_passed` | バリデーション結果 |
| `environment.git_commit` | 実行時のgitコミットハッシュ |

## 比較指標

| 指標 | 定義 | 用途 |
|------|------|------|
| **当選政党一致率** | 予測 `winner_party` と比較対象の一致率 | 主要精度指標 |
| **議席数MAE** | 政党別 `abs(予測席数 - 比較席数)` の平均 | 全体精度 |
| **投票率相関** | 予測投票率と比較投票率のPearson相関係数 | モデル校正 |
| **接戦区精度** | margin下位25%選挙区での当選者一致率 | 難問への対応力 |

## 投票決定要因の重み（デフォルト）

シミュレーションの投票行動は6つの要因で決定される。これらの重みを変更して実験を再実行し、精度への影響を比較できる。

| 要因 | 重み | 説明 |
|------|------|------|
| `party_loyalty` | 0.30 | 過去の支持政党への忠誠度 |
| `policy_alignment` | 0.25 | 政策と個人の課題の一致度 |
| `candidate_appeal` | 0.20 | 候補者個人の魅力・知名度 |
| `media_influence` | 0.10 | メディア報道・SNSの影響 |
| `local_connection` | 0.10 | 地域との繋がり・地元活動 |
| `strategic_voting` | 0.05 | 戦略的投票（死票回避） |

## 実装ファイル

| ファイル | 役割 |
|----------|------|
| `backend/app/services/experiment_manager.py` | 実験ディレクトリ作成、メタデータ書き込み、設定スナップショット、一覧・ロード |
| `backend/app/services/experiment_comparison.py` | 実験間比較、実選挙結果比較、レポート生成 |
| `backend/app/services/simulation/engine.py` | `run_experiment()` メソッド（バージョン管理付き実行） |
| `scripts/run_experiment.py` | CLI: 実験実行・一覧・詳細・比較 |
| `scripts/load_actual_results.py` | CLI: 実選挙結果投入 |

## 選挙当日（2/8）のワークフロー

1. **事前**: 異なるパラメータで複数の実験を保存しておく
2. **開票速報**: `load_actual_results.py --summary-only` で速報値（投票率・議席数）を投入
3. **確定値**: 全選挙区の結果CSVを入手後、`load_actual_results.py --csv` で投入
4. **分析**: `--compare-all-actual` で全実験の精度を一括比較し、最も精度の高いパラメータ設定を特定
