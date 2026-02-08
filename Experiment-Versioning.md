# 実験バージョン管理

シミュレーション実験をバージョン管理し、パラメータ変更の影響追跡と実選挙結果（2026/2/8）との比較を可能にするシステム。

## 概要

本プロジェクトでは3つのフェーズで実験を行っている:

- **Phase 1 (v1〜v3c)**: ルールベースの6要因加重モデル。決定的（シード固定で完全再現可能）
- **Phase 2 (v4〜v7)**: LLMペルソナ投票。Claude等のLLMにペルソナとして投票判断させる（非決定的）
- **Phase 3 (v8〜v10)**: キャリブレーション付きLLM。Phase 2のバイアス補正（投票率デカップリング・事後キャリブレーション・メモリアーキテクチャ）

実験を実行するたびに、結果・パラメータ・設定ファイル・ソースコードのスナップショットが保存される。

## ディレクトリ構造

### 実験スナップショット（experiments/）

各バージョンの設定・コード・結果を凍結保存:

```
experiments/
  experiment_log.md                    # 実験ジャーナル（全実験の設計・結果記録）
  v1_pilot_rule_based/
    experiment.json                    # 実験設定
    config/
      persona_config.json              # ペルソナ設定スナップショット
      manifesto_policies.json          # マニフェスト設定スナップショット
    results/
      district_results.csv             # 選挙区別結果
      proportional_results.csv         # 比例代表結果
      summary.json                     # サマリー
    source_snapshot/                    # コードスナップショット
      engine.py
      persona_generator.py
      vote_calculator.py
      ...
  v2_full_289_rule_based/
  v3a_policy_focused/
  v3b_anti_establishment/
  v3c_high_turnout/
  v4a_llm_pilot/
  v5a_discussion/
  v6a_timeline/
  v7a_reasoned_pilot/
  v8a_calibrated_pilot/
  v8b_calibrated_pilot/
  v10a_demographic_pilot/
  v10b_memory_pilot/
```

### 実験結果（results/）

個別実行の結果を保存:

```
results/
  experiments/
    sim_20260208_030926_seed42/         # ルールベース実験
      metadata.json                     # パラメータ・タイミング・ステータス
      district_results.csv              # 選挙区別当選者・得票数
      proportional_results.csv          # 比例代表議席配分
      summary.json                      # 全体統計
      validation_report.json            # データ整合性検証
      config_snapshot/                  # 設定凍結コピー
    v4_20260208_105645_seed42/          # LLM実験
    v5a_20260208_123916_seed42/         # 議論シミュレーション
    v6a_20260208_170701_seed42/         # 時系列イベント
    v7a_20260208_132154_seed42/         # 理由付き投票
    v8a_20260208_141946_seed42/         # キャリブレーション付き（Run 1）
    v8a_20260208_172147_seed42/         # キャリブレーション付き（Run 2）
    v8a_20260208_172152_seed42/         # キャリブレーション付き（Run 3）
    v8a_20260208_172409_seed42/         # キャリブレーション付き（Run 4）
    v8b_20260208_143537_seed42/         # デカップリングのみ（コントロール）
    v10a_20260208_152131_seed42/        # 人口統計ペルソナ（Run 1）
    v10a_20260208_171834_seed42/        # 人口統計ペルソナ（Run 2）
    v10a_20260208_171845_seed42/        # 人口統計ペルソナ（Run 3）
    v10b_20260208_152135_seed42/        # 人口統計+メモリ
    ai_pipeline_20260208_035221/        # マルチAIパイプライン（289区）
  aggregated/                           # マルチシード集計
    multi_seed_summary.json             # v2 (5シード集計)
    v3a_multi_seed_summary.json
    v3b_multi_seed_summary.json
    v3c_multi_seed_summary.json
```

**実験ID命名規則**:
- ルールベース: `sim_{YYYYMMDD}_{HHMMSS}_seed{N}`
- LLM（Phase 2）: `v{X}_{YYYYMMDD}_{HHMMSS}_seed{N}` または `v{X}a_{YYYYMMDD}_{HHMMSS}_seed{N}`
- キャリブレーション（Phase 3）: `v8a_{YYYYMMDD}_{HHMMSS}_seed{N}`, `v10a_...`, `v10b_...`
- AIパイプライン: `ai_pipeline_{YYYYMMDD}_{HHMMSS}`

## 実験設計の3フェーズ

### Phase 1: ルールベース（v1〜v3c）

全ペルソナの投票行動を **6要因加重モデル + ガウシアンノイズ** で決定。LLM呼び出しなし。

| 実験 | 選挙区 | シード | 主な変更点 |
|------|--------|--------|-----------|
| v1 | 10 (パイロット) | 42 | ベースライン |
| v2 | 289 (全区) | 42,123,7,99,314 | v1の全区展開 |
| v3a | 289 | 42,99,123 | policy_alignment +0.35, party_loyalty -0.20 |
| v3b | 289 | 42,99,123 | party_loyalty -0.15, swing_noise +0.05 |
| v3c | 289 | 42,99,123 | turnout_boost +0.08 |

### Phase 2: LLMペルソナ（v4〜v7）

ペルソナの投票行動をLLMに委ねる。設計原則:
1. **ペルソナ固定**: 同一シード・同一分布でペルソナ生成
2. **候補者固定**: `candidates.csv` の実在候補者データを使用
3. **比較可能性**: v2をベースラインとして差分比較
4. **再現性**: シード・プロンプト・モデル・温度パラメータを全て記録

| 実験 | 方式 | 選挙区 | コンセプト | 実行時間 |
|------|------|--------|-----------|---------|
| v4a | LLM全ペルソナ | 10 | ペルソナになりきって投票判断 | 19分 |
| v5a | ペルソナ間議論 | 10 | 5人グループで3ターン議論後に投票 | 102分 |
| v6a | 時系列イベント反応 | 10 | 5日間のニュースに反応しつつ投票 | 180分 |
| v7a | 理由付き投票 | 10 | 投票理由を自然言語で説明 | 40分 |

**Phase 2で発見されたバイアス**:
- 投票率過大評価（75.5%〜88.7%）
- CHUDO（中道改革連合）への偏向
- イベント駆動の過剰反応

### Phase 3: キャリブレーション付きLLM（v8〜v10）

Phase 2のバイアスを補正する3段階パイプラインを導入。

**v8a/v8bの3段階デカップリング**:
1. **Stage 1** — ルールベース投票率決定（目標55% ± 5%）
2. **Stage 2** — LLMによる候補者選択（分布アンカリング付き）
3. **Stage 3** — 事後キャリブレーション（Argyle et al. 2023 raking手法、強度0.3）

| 実験 | 方式 | 選挙区 | コンセプト | 実行時間 |
|------|------|--------|-----------|---------|
| v8a | デカップリング+キャリブレーション | 10 | 3段階パイプライン | 5-7分 |
| v8b | デカップリングのみ（コントロール） | 10 | Stage 3を無効化 | 6分 |
| v10a | 人口統計ペルソナ（メモリなし） | 10 | 国勢調査データからペルソナ生成 | 2分 |
| v10b | 人口統計ペルソナ+4層メモリ | 10 | 歴史・経済・エピソード・キャリブレーション | 12分 |

**v10bの4層メモリアーキテクチャ**:
1. **実選挙記憶**: 2017/2021/2024年の投票パターン
2. **経済コンテキスト**: GDP成長率、失業率、インフレ率
3. **エピソード記憶**: スキャンダル、政策発表、ニュースイベント
4. **キャリブレーション**: 過去の支持分布に基づくアンカリング

## 投票決定要因の重み（デフォルト）

ルールベース実験での6要因:

| 要因 | 重み | 説明 |
|------|------|------|
| `party_loyalty` | 0.30 | 過去の支持政党への忠誠度 |
| `policy_alignment` | 0.25 | 政策と個人の課題の一致度 |
| `candidate_appeal` | 0.20 | 候補者個人の魅力・知名度 |
| `media_influence` | 0.10 | メディア報道・SNSの影響 |
| `local_connection` | 0.10 | 地域との繋がり・地元活動 |
| `strategic_voting` | 0.05 | 戦略的投票（死票回避） |

## CLIスクリプト

| スクリプト | 用途 |
|-----------|------|
| `scripts/run_pilot_simulation.py` | パイロット（10選挙区）実行 |
| `scripts/run_full_simulation.py` | 全289選挙区・マルチシード実行 |
| `scripts/run_v3_experiments.py` | v3a/b/cパラメータバリアント実行 |
| `scripts/run_v4_llm_persona.py` | LLMペルソナ投票実験 |
| `scripts/run_v5_discussion.py` | ペルソナ間議論シミュレーション |
| `scripts/run_v6_timeline.py` | ニュース時系列反応 |
| `scripts/run_v7_reasoned_vote.py` | 理由付き投票 |
| `scripts/run_v10a_demographic.py` | 人口統計ペルソナ（メモリなし） |
| `scripts/run_v10b_memory.py` | 人口統計ペルソナ+メモリ |
| `scripts/aggregate_multi_seed.py` | マルチシード結果集計 |
| `scripts/run_experiment.py` | 統合実験ランナー（比較機能付き） |
| `scripts/load_actual_results.py` | 実選挙結果投入 |
| `scripts/create_archive.py` | 全データアーカイブ作成 |

## メタデータスキーマ

各実験の `metadata.json` に記録される情報:

| フィールド | 内容 |
|-----------|------|
| `experiment_id` | 一意な実験ID |
| `created_at` | 実行日時（JST） |
| `duration_seconds` | 実行時間 |
| `parameters.seed` | 乱数シード |
| `parameters.personas_per_district` | 選挙区あたりのペルソナ数 |
| `parameters.model` | 使用LLMモデル（v4以降） |
| `parameters.temperature` | LLM温度パラメータ（v4以降） |
| `parameters.num_districts` | 対象選挙区数 |
| `parameters.calibration_strength` | キャリブレーション強度（v8以降） |
| `parameters.memory_layers` | メモリ層構成（v10b） |
| `parameters.persona_generator` | ペルソナ生成方式（v10以降） |
| `config_versions.*_hash` | 設定ファイルのSHA256ハッシュ |
| `config_versions.factor_weights` | 投票決定要因の重み |
| `results_summary` | 投票率・議席数等のサマリー |
| `environment.git_commit` | 実行時のgitコミットハッシュ |

## 比較指標

| 指標 | 定義 | 用途 |
|------|------|------|
| **当選政党一致率** | 予測 `winner_party` と比較対象の一致率 | 主要精度指標 |
| **議席数MAE** | 政党別 `abs(予測席数 - 比較席数)` の平均 | 全体精度 |
| **投票率相関** | 予測投票率と比較投票率のPearson相関係数 | モデル校正 |
| **接戦区精度** | margin下位25%選挙区での当選者一致率 | 難問への対応力 |

## 選挙後の比較計画

```bash
# 実選挙結果の投入
python scripts/load_actual_results.py --csv actual_results.csv

# 各実験との比較
python scripts/run_experiment.py --compare-actual <experiment_id>

# 全実験一括比較
python scripts/run_experiment.py --compare-all-actual
```

## 実装ファイル

| ファイル | 役割 |
|----------|------|
| `backend/app/services/experiment_manager.py` | 実験ディレクトリ作成、メタデータ書き込み、設定スナップショット |
| `backend/app/services/experiment_comparison.py` | 実験間比較、実選挙結果比較、レポート生成 |
| `backend/app/services/simulation/engine.py` | シミュレーションエンジン（ルールベース + LLM対応） |
| `backend/app/services/simulation/llm_voter.py` | LLMペルソナ投票サービス |
| `backend/app/services/simulation/vote_calculator.py` | 6要因加重投票計算 |
| `backend/app/services/simulation/demographic_persona_generator.py` | 人口統計ベースのペルソナ生成（v10以降） |
| `backend/app/services/simulation/memory/` | 4層メモリアーキテクチャ（v10b） |
