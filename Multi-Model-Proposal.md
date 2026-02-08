# マルチモデル実験提案: Claude以外のLLMによる比較検証

## 1. 背景と動機

本プロジェクトのLLM実験（v4a〜v8b）は全てClaude Sonnet 4を使用している。しかし、先行研究では**モデルによって政治的バイアスの方向・強度が大きく異なる**ことが報告されている。

- [Stanford Report (2025)](https://news.stanford.edu/stories/2025/05/ai-models-llms-chatgpt-claude-gemini-partisan-bias-research-study): OpenAIモデルが最も強い左派バイアス、Google・DeepSeekは比較的ニュートラル
- [FlockVote (2025)](https://arxiv.org/abs/2512.05982): 単一モデルでの実験は「訓練データの偏りによるスキュー」の影響を分離できない
- [マルチエージェント討論研究 (2025)](https://arxiv.org/html/2506.11825v1): 異なるモデル間でバイアスの方向が異なることを確認

**単一モデル依存の問題点:**

1. 結果がClaude固有のバイアスなのか、LLM共通の傾向なのか判別できない
2. Chudo偏重がClaude特有の特性か、中道政党への一般的なLLMバイアスか不明
3. 選挙予測の信頼性向上にはモデル間のアンサンブルが不可欠

---

## 2. 提案するモデルと選定理由

OpenRouter経由で利用可能な以下のモデルでの実験を提案する。

### 実施モデル一覧（4モデル、決定済み）

| 優先度 | モデル | OpenRouter ID | 選定理由 | 推定コスト/10区 |
|--------|--------|--------------|---------|----------------|
| 1 | **GPT-4o** | `openai/gpt-4o` | 先行研究で最も左派バイアスが強いと報告。Claudeとの対照実験に最適 | ~$5-8 |
| 2 | **DeepSeek V3** | `deepseek/deepseek-chat` | ニュートラルに近いと報告。コスト1/40でコスパ優秀。全289区展開の最有力候補 | ~$0.3-0.5 |
| 3 | **Gemini 2.0 Flash** | `google/gemini-2.0-flash-001` | Googleモデルは比較的ニュートラル。高速・低コスト。キャッシュ90%割引あり | ~$0.5-1 |
| 4 | **Qwen 2.5 72B** | `qwen/qwen-2.5-72b-instruct` | Alibaba発。日本語能力が高く東アジア文脈の理解度に期待。異なる文化圏の視点 | ~$0.5-1 |

### 選定の根拠

```
バイアスの分布（先行研究に基づく推定）:

左派 ←──────────────────────────────→ 右派
  │                                     │
  GPT-4o   Claude   Gemini   DeepSeek   Qwen
  │        Sonnet   Flash    V3         2.5
  │          │        │        │         │
  ▼          ▼        ▼        ▼         ▼
 強い       中程度    弱い     ほぼ       不明
 左派       左派     左派     ニュートラル  （東アジア視点）

 ★ 実施決定モデル: GPT-4o / DeepSeek V3 / Gemini 2.0 Flash / Qwen 2.5 72B
 ★ ベースライン:   Claude Sonnet 4（既存v8a/v8b）
```

---

## 3. 実験設計

### 3.1 基本方針

既存のv8aアーキテクチャ（デカップリング方式）をベースに、Stage 2のLLMモデルのみを差し替える。

```
Stage 1: ルールベース投票率決定 ← 全モデル共通（変更なし）
Stage 2: LLM候補者選択         ← モデルを差し替え
Stage 3: 事後キャリブレーション  ← 全モデル共通（strength=0.3）
```

### 3.2 実験マトリクス

| 実験ID | モデル | 選挙区 | シード | キャリブレーション | 目的 |
|--------|--------|--------|--------|-------------------|------|
| v10a-gpt4o | GPT-4o | 10（パイロット） | 42 | あり | 左派バイアス最大モデルとの対照 |
| v10b-gpt4o | GPT-4o | 10（パイロット） | 42 | なし | キャリブレーション効果のモデル依存性 |
| v10a-deepseek | DeepSeek V3 | 10（パイロット） | 42 | あり | ニュートラルモデルの結果検証 |
| v10b-deepseek | DeepSeek V3 | 10（パイロット） | 42 | なし | 低バイアスモデルでのキャリブレーション不要性検証 |
| v10a-gemini | Gemini 2.0 Flash | 10（パイロット） | 42 | あり | Googleモデルのバランス感覚検証 |
| v10b-gemini | Gemini 2.0 Flash | 10（パイロット） | 42 | なし | 高速モデルの全区展開可能性 |
| v10a-qwen | Qwen 2.5 72B | 10（パイロット） | 42 | あり | 東アジア文脈の理解度検証 |
| v10b-qwen | Qwen 2.5 72B | 10（パイロット） | 42 | なし | 異文化圏モデルのバイアス方向 |

### 3.3 統制すべき条件

以下を全実験で固定する:

- **ペルソナ**: seed=42で生成した同一の100ペルソナ/選挙区
- **候補者データ**: 同一の`candidates.csv`
- **プロンプト**: v8aと同一のCALIBRATED_SYSTEM_PROMPT
- **温度パラメータ**: temperature=0.7
- **選挙区**: 同一の10パイロット選挙区
- **投票率決定**: Stage 1のルールベース（全モデル共通）
- **キャリブレーション**: strength=0.3（該当実験のみ）

### 3.4 実行コマンド

`run_v8_calibrated_vote.py` は既に `--model` 引数に対応している（`DEFAULT_MODEL` からのフォールバック）。
各モデルの実行コマンドは以下の通り:

```bash
# GPT-4o（キャリブレーションあり/なし）
python scripts/run_v8_calibrated_vote.py --mode pilot --seed 42 --model openai/gpt-4o
python scripts/run_v8_calibrated_vote.py --mode pilot --seed 42 --model openai/gpt-4o --no-calibration

# DeepSeek V3（キャリブレーションあり/なし）
python scripts/run_v8_calibrated_vote.py --mode pilot --seed 42 --model deepseek/deepseek-chat
python scripts/run_v8_calibrated_vote.py --mode pilot --seed 42 --model deepseek/deepseek-chat --no-calibration

# Gemini 2.0 Flash（キャリブレーションあり/なし）
python scripts/run_v8_calibrated_vote.py --mode pilot --seed 42 --model google/gemini-2.0-flash-001
python scripts/run_v8_calibrated_vote.py --mode pilot --seed 42 --model google/gemini-2.0-flash-001 --no-calibration

# Qwen 2.5 72B（キャリブレーションあり/なし）
python scripts/run_v8_calibrated_vote.py --mode pilot --seed 42 --model qwen/qwen-2.5-72b-instruct
python scripts/run_v8_calibrated_vote.py --mode pilot --seed 42 --model qwen/qwen-2.5-72b-instruct --no-calibration
```

モデル名は `metadata.json` に自動記録される。コード変更は不要。

---

## 4. 比較分析の指標

### 4.1 モデル間比較指標

| 指標 | 説明 | 期待される知見 |
|------|------|-------------|
| **政党別議席数** | 各モデルのLDP/Chudo/Ishin等の議席分布 | モデル間でChudo偏重の程度が異なるか |
| **v8a（Claude）との一致率** | 10区中何区でClaude v8aと同じ当選者か | モデル間の結果のばらつき |
| **v1（ルールベース）との一致率** | ルールベースとの乖離度 | どのモデルが最もルールベースに近いか |
| **投票先分布のエントロピー** | 候補者への票の分散度 | モデルが特定政党に集中するか分散するか |
| **接戦区の票差** | 1位と2位の票差 | モデルの「確信度」の違い |
| **アーキタイプ別投票パターン** | ペルソナ類型ごとの政党支持率 | どのペルソナでモデル間の差が大きいか |

### 4.2 アンサンブル予測

全モデルの結果を統合したアンサンブル予測を構成する:

```
アンサンブル予測 = Σ (モデルi の結果 × 重みi)

重み設定案:
- 等重み: 各モデル 1/N
- 性能ベース: v1との一致率で重み付け
- バイアス分散ベース: バイアスが小さいモデルに高い重み
```

---

## 5. 実装スケジュール

### Phase A: パイロット10区で4モデル実験（コード変更不要）

1. GPT-4o でパイロット10区実行（キャリブレーションあり/なし）
2. DeepSeek V3 でパイロット10区実行（キャリブレーションあり/なし）
3. Gemini 2.0 Flash でパイロット10区実行（キャリブレーションあり/なし）
4. Qwen 2.5 72B でパイロット10区実行（キャリブレーションあり/なし）
5. Claude v8a/v8bとの比較レポート作成

推定総コスト: **~$7-12**（8実験、全モデル合計）

### Phase B: 分析・アンサンブル構築

6. モデル間バイアスの定量比較（政党別議席数、選挙区一致率、アーキタイプ別投票パターン）
7. 5モデル（Claude + 4新規）のアンサンブル予測の構成と評価
8. キャリブレーション効果のモデル依存性分析

### Phase C: 全289区展開

9. コスト効率の良いモデル（DeepSeek V3, Gemini Flash）で289選挙区展開
10. 選挙後の実結果との比較
11. 論文・レポート用の分析

推定総コスト: **DeepSeek全区 ~$10 / Gemini全区 ~$15 / GPT-4o全区 ~$150-250**

---

## 6. 期待される成果

### 6.1 学術的貢献

1. **モデル間バイアスの定量比較**: 日本の選挙文脈で、複数LLMの政治的バイアスを初めて体系的に比較
2. **キャリブレーション効果のモデル依存性**: 事後キャリブレーションがモデルによって効果が異なるか検証
3. **アンサンブル予測の有効性**: 複数モデルの統合が単一モデルより正確か検証

### 6.2 実用的貢献

1. **最適モデルの特定**: 日本の選挙予測に最適なLLMの特定
2. **コスト効率の分析**: DeepSeek（1/40コスト）で十分な精度が得られるか検証
3. **バイアス緩和手法の確立**: モデル選択 + キャリブレーション + アンサンブルの最適な組み合わせ

### 6.3 各モデルに期待する知見

| モデル | 期待される知見 |
|--------|-------------|
| GPT-4o | Claude以上のChudo偏重が見られるか。先行研究の「最も強い左派バイアス」が日本の文脈でも成立するか |
| DeepSeek V3 | ニュートラルな結果が得られればLDP優勢に。コスト1/40で全289区展開の最有力候補 |
| Gemini 2.0 Flash | Googleモデルのバランス感覚。高速かつ低コストで全区展開の第2候補 |
| Qwen 2.5 72B | 東アジア文脈の理解度。日本の政治構造により親和的な結果が得られる可能性。日本語能力の高さにも期待 |

---

## 7. リスクと緩和策

| リスク | 影響 | 緩和策 |
|--------|------|--------|
| モデルが日本語プロンプトを正確に理解しない | 投票判断の質が低下 | パースエラー率で判断。Qwen/DeepSeekは日本語対応が良好と報告されている |
| モデル間でレスポンス形式が異なる | パース失敗 | JSON出力を強制するシステムプロンプト。パースエラー率を記録 |
| APIレート制限 | 実験時間の増加 | バッチサイズの動的調整。OpenRouterのレートリミット確認 |
| コスト超過 | 予算制約 | パイロット10区で先に検証。低コストモデル（DeepSeek, Gemini Flash）を優先 |

---

## 8. まとめ

Claude Sonnet 4に加えて**GPT-4o, DeepSeek V3, Gemini 2.0 Flash, Qwen 2.5 72B**の4モデルで実験を行う。

- **バイアスの多様性**: 左派バイアス最大（GPT-4o）、ニュートラル（DeepSeek）、中間（Gemini）、東アジア視点（Qwen）でバイアスのスペクトルをカバー
- **コスト効率**: DeepSeek V3（~$0.3-0.5/10区）とGemini Flash（~$0.5-1/10区）により、全289区展開のコスト障壁を大幅に低減
- **アンサンブル**: 5モデル（Claude含む）のアンサンブル予測により、単一モデルの精度を上回る可能性が高い（FlockVote, Stanford Bias Study）
- **コード変更不要**: 既存の `--model` 引数で即座に実行可能

## 参考文献

1. Stanford Report (2025). "Study finds perceived political bias in popular AI models." [Link](https://news.stanford.edu/stories/2025/05/ai-models-llms-chatgpt-claude-gemini-partisan-bias-research-study)
2. FlockVote (2025). "LLM-Empowered Agent-Based Modeling for Simulating U.S. Presidential Elections." [Link](https://arxiv.org/abs/2512.05982)
3. マルチエージェント討論のバイアス研究 (2025). [Link](https://arxiv.org/html/2506.11825v1)
4. LLM政治バイアス評価 (2025). [Link](https://link.springer.com/article/10.1007/s42001-025-00376-w)
5. OpenRouter Models. [Link](https://openrouter.ai/models)
