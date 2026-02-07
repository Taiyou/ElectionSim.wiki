# データ・ペルソナ

## 概要

本システムでは、公的統計データに基づく有権者ペルソナモデルと、選挙区レベルの詳細なデモグラフィック・政治データを活用します。

データは `persona_data/` ディレクトリに CSV/JSON 形式で格納され、バックエンドAPI経由でフロントエンドに提供されます。

---

## ディレクトリ構成

```
persona_data/
├── persona_config.json                    # 12有権者類型の定義
├── prefecture_demographics.json           # 47都道府県の人口統計
├── socioeconomic_indicators.json          # 社会経済指標
├── political_tendencies.json              # 政治傾向
├── regional_issues.json                   # 地域別争点
├── voter_profiles.json                    # 類型分布（都道府県別）
├── data_sources.csv                       # データ出典一覧
├── districts/                             # 選挙区別CSV
│   ├── all_districts_persona_data.csv     # 統合データ（75+列）
│   ├── districts_demographics.csv         # 人口・年齢・世帯
│   ├── districts_political_tendencies.csv # 投票率・政党支持・スイング
│   ├── districts_socioeconomic.csv        # 所得・産業・失業率
│   ├── districts_regional_issues.csv      # 上位3争点
│   └── districts_voter_profiles.csv       # 類型構成比
└── youtube/
    ├── README.md
    └── 2026-02-08/
        ├── channels.csv                   # チャンネルデータ
        └── videos.csv                     # 動画データ
```

---

## 有権者ペルソナ（12類型）

`persona_config.json` で定義される12種類の有権者アーキタイプ:

| # | 類型名（日本語） | 年齢層 | 居住地域 | 投票率 | スイング傾向 |
|---|-----------------|--------|---------|--------|-------------|
| 1 | 都市部若年労働者 | 18-34 | 都市 | 低 | 高 |
| 2 | 郊外ファミリー | 30-49 | 郊外 | 中 | 中 |
| 3 | 中年サラリーマン | 40-59 | 都市/郊外 | 中 | 中 |
| 4 | 中年女性労働者 | 40-59 | 都市/郊外 | 中 | 中 |
| 5 | 農村部農業者 | 全年齢 | 農村 | 高 | 低 |
| 6 | 高齢年金生活者 | 70+ | 全域 | 高 | 低 |
| 7 | 自営業・中小企業 | 全年齢 | 全域 | 中 | 中 |
| 8 | 公務員 | 全年齢 | 全域 | 高 | 低 |
| 9 | 大学生 | 18-24 | 都市 | 低 | 高 |
| 10 | 専業主婦/主夫 | 全年齢 | 郊外 | 中 | 中 |
| 11 | 非正規雇用者 | 全年齢 | 全域 | 低 | 高 |
| 12 | 労組組合員 | 全年齢 | 全域 | 高 | 低 |

各類型には以下の属性が定義されています:

- **基本属性**: 年齢層、性別、居住地域、職業分類
- **政治的関与度**: low / moderate / high
- **主な関心事項**: 経済、社会保障、子育て、外交、環境 等
- **投票行動**: 投票率 (`turnout_probability`), スイング傾向 (`swing_tendency`)
- **情報源**: テレビ、新聞、SNS、口コミ 等

---

## 都道府県データ

### 人口統計 (`prefecture_demographics.json`)

47都道府県それぞれについて:

```json
{
  "prefecture_code": 13,
  "prefecture": "東京都",
  "total_population": 14047594,
  "eligible_voters": 11500000,
  "age_distribution": {
    "18-29": 0.14, "30-39": 0.15, "40-49": 0.16,
    "50-59": 0.14, "60-69": 0.12, "70+": 0.29
  },
  "gender_ratio": { "male": 0.49, "female": 0.51 },
  "household_type": { "single": 0.47, "couple": 0.18, "family": 0.30, "other": 0.05 },
  "urbanization": "urban",
  "urbanization_rate": 0.99
}
```

### 社会経済指標 (`socioeconomic_indicators.json`)

- 平均年収
- 失業率
- 大学進学率
- 主要産業構成（第一次/第二次/第三次）

### 政治傾向 (`political_tendencies.json`)

- 投票率（2021年衆院選、2017年衆院選）
- 政党支持率（13政党）
- イデオロギー分布（保守/中道/革新）
- スイング有権者比率

### 地域別争点 (`regional_issues.json`)

各都道府県のトップ3争点と優先度スコア:

```json
{
  "prefecture_code": 1,
  "prefecture": "北海道",
  "top_issues": [
    { "issue": "地方創生・過疎化対策", "priority": 0.85 },
    { "issue": "農業・漁業振興", "priority": 0.78 },
    { "issue": "社会保障・医療", "priority": 0.72 }
  ]
}
```

---

## 選挙区別CSV（6ファイル）

`persona_data/districts/` に289選挙区分のデータを格納:

### all_districts_persona_data.csv（統合データ）

75列以上のカラムを持つ包括的データ。各行が1選挙区に対応。

主要カラムグループ:

| カテゴリ | カラム例 | 説明 |
|---------|---------|------|
| 基本情報 | district_id, name, prefecture | 選挙区識別 |
| 人口 | population, eligible_voters | 人口・有権者数 |
| 年齢分布 | age_18_29, age_30_39, ... | 年齢層別割合 |
| 性別 | male_ratio, female_ratio | 性別比 |
| 世帯 | single_household, family_household | 世帯類型比率 |
| 産業 | primary_industry, secondary, tertiary | 産業構成比率 |
| 経済 | avg_income, unemployment_rate | 所得・雇用 |
| 教育 | university_rate | 大学進学率 |
| 投票率 | turnout_2021, turnout_2017 | 過去の投票率 |
| 政党支持 | support_ldp, support_cdp, ... | 13政党支持率 |
| イデオロギー | conservative, center, progressive | 保守/中道/革新 |
| 争点 | issue_1, issue_2, issue_3, priority_1, ... | 上位3争点 |
| ペルソナ | archetype_urban_young, ... | 12類型の構成比 |

### 個別CSV

| ファイル | 内容 | 主要カラム |
|---------|------|-----------|
| `districts_demographics.csv` | 人口統計 | 人口、年齢、世帯 |
| `districts_political_tendencies.csv` | 政治傾向 | 投票率、政党支持、スイング率 |
| `districts_socioeconomic.csv` | 社会経済 | 所得、産業、失業率 |
| `districts_regional_issues.csv` | 地域争点 | 上位3争点 + 優先度 |
| `districts_voter_profiles.csv` | 有権者構成 | 12類型の構成比率 |

---

## YouTubeデータ

`persona_data/youtube/` に日付別ディレクトリでYouTubeデータを格納:

### channels.csv

| カラム | 説明 |
|--------|------|
| channel_id | YouTubeチャンネルID |
| channel_name | チャンネル名 |
| party_id | 関連政党ID |
| subscriber_count | 登録者数 |
| video_count | 動画数 |
| description | チャンネル概要 |

### videos.csv

| カラム | 説明 |
|--------|------|
| video_id | 動画ID |
| channel_id | チャンネルID |
| title | 動画タイトル |
| published_at | 公開日時 |
| view_count | 再生回数 |
| like_count | いいね数 |
| comment_count | コメント数 |
| duration | 動画長さ |
| tags | タグ |

---

## データソース（出典）

`data_sources.csv` にすべてのデータの出典を記録:

| データカテゴリ | 主要出典 | 出典機関 | データ基準年 |
|--------------|---------|---------|-------------|
| 人口統計 | 国勢調査（令和2年） | 総務省統計局 | 2020 |
| 社会経済 | 賃金構造基本統計調査 | 厚生労働省 | 最新 |
| 政治傾向 | 衆議院議員総選挙結果 | 総務省選挙部 | 2021 |
| 地域争点 | 各種世論調査・報道 | 各調査機関 | 2024 |
| 有権者プロファイル | 選挙人名簿登録者数 | 総務省 | 最新 |
| 候補者データ | 衆院選候補者データ | 日本経済新聞 | 最新 |

---

## データの活用方法

```
1. persona_data/ のCSV/JSON
        ↓
2. バックエンド起動時にロード (seed_youtube_news.py)
        ↓
3. API経由で提供 (GET /personas/*)
        ↓
4. フロントエンドで可視化
   - ArchetypeDistributionChart: 類型分布
   - VotingFactorsChart: 投票決定要因
   - JapanMap: 都道府県別勢力図
        ↓
5. AI予測パイプラインの補助データとしても活用
   - 各選挙区の人口構成・政治傾向をプロンプトに含める
```
