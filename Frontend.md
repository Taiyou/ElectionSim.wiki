# フロントエンド詳細

## 技術構成

- **Next.js 14.2** (App Router)
- **React 18.3** + **TypeScript 5.6**
- **Tailwind CSS 3.4** (スタイリング)
- **Recharts 2.13** (グラフ・チャート)
- **react-simple-maps 3.0** (地図表示)
- **SWR 2.2** (データフェッチ・キャッシュ)

## ページ構成（11ページ）

| パス | ページ名 | 説明 |
|------|----------|------|
| `/` | ダッシュボード | 議席予測サマリー、接戦区トップ、統計情報 |
| `/map` | 地図 | 都道府県別の勢力図をインタラクティブ地図で表示 |
| `/battleground` | 接戦区一覧 | 信頼度が低い選挙区のリスト |
| `/proportional` | 比例代表 | 11ブロック別の議席配分予測 |
| `/news` | ニュース | ニュース記事・世論調査・日別報道量 |
| `/youtube` | YouTube | チャンネル・動画・感情分析・日別トレンド |
| `/personas` | ペルソナ | 有権者類型分布・人口統計・政治傾向 |
| `/models` | モデル比較 | 本システムと外部予測モデルの比較 |
| `/district/[id]` | 選挙区詳細 | 個別選挙区の予測・候補者・履歴 |
| `/how-it-works` | 仕組み解説 | システムの動作説明 |
| `/layout.tsx` | 共通レイアウト | Header + Footer + グローバルスタイル |

## コンポーネント構成

```
src/
├── app/
│   ├── layout.tsx                    # ルートレイアウト
│   ├── page.tsx                      # ダッシュボード
│   ├── map/page.tsx                  # 地図表示 [NEW]
│   ├── battleground/page.tsx         # 接戦区一覧
│   ├── proportional/page.tsx         # 比例代表
│   ├── news/page.tsx                 # ニュース・世論調査
│   ├── youtube/page.tsx              # YouTube分析
│   ├── personas/page.tsx             # ペルソナ分析 [NEW]
│   ├── models/page.tsx               # モデル比較
│   ├── how-it-works/page.tsx         # 解説ページ
│   └── district/[id]/page.tsx        # 選挙区詳細
├── components/
│   ├── layout/
│   │   ├── Header.tsx                # ナビゲーションヘッダー
│   │   └── Footer.tsx                # フッター
│   ├── charts/
│   │   ├── JapanMap.tsx              # 日本地図 (react-simple-maps) [NEW]
│   │   ├── VotingFactorsChart.tsx    # 投票決定要因チャート [NEW]
│   │   ├── ArchetypeDistributionChart.tsx  # 有権者類型分布 [NEW]
│   │   ├── SeatDistribution.tsx      # 議席分布バーチャート
│   │   ├── PollingChart.tsx          # 世論調査推移チャート
│   │   ├── NewsDailyChart.tsx        # ニュース日別推移
│   │   ├── YouTubeDailyChart.tsx     # YouTube日別推移
│   │   ├── SentimentChart.tsx        # 感情分析チャート
│   │   └── ModelComparisonChart.tsx  # モデル比較チャート
│   ├── models/
│   │   └── ModelDetailCard.tsx       # モデル比較カード [NEW]
│   └── prediction/
│       ├── PredictionCard.tsx        # 予測カード
│       ├── DistrictList.tsx          # 選挙区リスト
│       ├── CandidateRank.tsx         # 候補者順位表示
│       ├── PartyBadge.tsx            # 政党バッジ
│       └── ConfidenceBadge.tsx       # 信頼度バッジ
├── lib/
│   ├── api-client.ts                 # バックエンドAPIクライアント
│   └── constants.ts                  # 定数（政党カラー・APIベースURL等）
├── types/
│   ├── index.ts                      # TypeScript型定義 (300+行)
│   └── react-simple-maps.d.ts        # react-simple-maps型宣言 [NEW]
└── public/
    └── japan-prefectures.topojson    # 日本地図TopoJSONデータ [NEW]
```

---

## 各ページの詳細

### ダッシュボード (`/`)

メイン画面。以下のセクションで構成:

1. **議席予測サマリー**: 全465議席の政党別予測議席数（小選挙区 + 比例）
2. **過半数ライン表示**: 233議席ラインのビジュアル表示
3. **議席分布チャート**: Recharts バーチャートで政党カラーを反映
4. **接戦区ハイライト**: 信頼度lowの選挙区を優先表示
5. **信頼度分布**: high / medium / low の分布
6. **最終更新日時**: batch_id ベースの更新タイムスタンプ

### 地図 (`/map`)

- **react-simple-maps** + TopoJSON による日本地図描画
- 都道府県をクリックで詳細表示
- 優勢政党に応じた色分け（政党カラー）
- 接戦区数・候補者数の表示

### ニュース (`/news`)

- ニュース記事一覧（メディア別・政党別フィルター）
- 世論調査の推移チャート（PollingChart）
- 日別報道量チャート（NewsDailyChart）
- モデル比較セクション

### YouTube (`/youtube`)

- チャンネル一覧（登録者数・動画数）
- 動画一覧（再生数・いいね数・感情スコア）
- 政党別感情分析（SentimentChart）
- 日別トレンド（YouTubeDailyChart）

### ペルソナ (`/personas`)

- 12有権者類型の分布チャート（ArchetypeDistributionChart）
- 投票決定要因の可視化（VotingFactorsChart）
- 都道府県別人口統計
- 政治傾向データ

### モデル比較 (`/models`)

- 本システムの予測と外部モデルの予測を並列比較
- ModelDetailCard で各モデルの詳細を表示
- 政党別議席数の差分表示

---

## チャートコンポーネント詳細

### JapanMap.tsx

react-simple-maps を使用したインタラクティブ地図。

- データソース: `public/japan-prefectures.topojson`
- 都道府県ごとの優勢政党をカラーで表示
- ホバーでツールチップ（選挙区数・接戦区数等）
- クリックで詳細遷移

### ArchetypeDistributionChart.tsx

12種類の有権者類型の分布を表示。

- Recharts バーチャート
- 類型名（日本語）+ 構成比率
- 全国平均 vs 都道府県別の比較

### VotingFactorsChart.tsx

投票行動を決定する主要因の重み付け表示。

- 経済・社会保障・子育て・外交等のファクターを可視化
- 都道府県ごとの差異を表示

---

## データフェッチ

### APIクライアント (`lib/api-client.ts`)

バックエンドの全エンドポイントをラップ:

```typescript
// 予測系
fetchPredictionSummary()         // GET /predictions/summary
fetchLatestPredictions()          // GET /predictions/latest
fetchDistrictPrediction(id)       // GET /predictions/district/{id}
fetchDistrictHistory(id)          // GET /predictions/district/{id}/history
fetchBattleground()               // GET /predictions/battleground

// 選挙区
fetchDistricts()                  // GET /districts
fetchDistrictDetail(id)           // GET /districts/{id}
fetchMapSummary()                 // GET /districts/map-summary

// 比例
fetchProportionalBlocks()         // GET /proportional/blocks

// メディア分析
fetchYouTubeSummary()             // GET /youtube/summary
fetchNewsSummary()                // GET /news/summary
fetchModelComparison()            // GET /news/model-comparison

// ペルソナ
fetchPersonaSummary()             // GET /personas/summary
```

### キャッシュ戦略

- **ISR (Incremental Static Regeneration)**: `revalidate: 1200`（20分間隔）
- **SWR**: クライアントサイドのデータ取得・キャッシュ
- バックグラウンドリバリデーションによるスムーズな更新

---

## TypeScript型定義

`types/index.ts` で300+行の型定義:

### コアの型

```typescript
interface Party { id, name_ja, name_short, color, leader, coalition_group }
interface District { id, name, prefecture, prefecture_code, district_number, registered_voters, candidates }
interface Candidate { id, name, party_id, age, is_incumbent, previous_wins, dual_candidacy }
interface Prediction { district_id, predicted_winner_party_id, confidence, confidence_score,
                       analysis_summary, news_summary, sns_summary, key_factors, candidate_rankings }
```

### 分析系の型

```typescript
// YouTube
interface YouTubeChannel, YouTubeVideo, YouTubeSentiment, YouTubeDailyStats
interface YouTubeSummary { total_videos, total_views, avg_sentiment, channels, sentiments, daily_stats }

// ニュース
interface NewsArticle, NewsPolling, NewsDailyCoverage
interface NewsSummary { total_articles, articles, polling, daily_coverage, source_breakdown }

// ペルソナ
interface PersonaArchetype { id, name_ja, age_range, turnout_probability, swing_tendency, ... }
interface PersonaSummary { total_archetypes, national_distribution, top_issues, demographics }

// 地図
interface PrefectureMapData { prefecture_code, total_districts, leading_party_id, battleground_count }
```

---

## レスポンシブデザイン

- Tailwind CSS のグリッドシステムによるレスポンシブレイアウト
- モバイル・タブレット・デスクトップ対応
- チャートは画面幅に応じて自動リサイズ
- ナビゲーションはモバイル時にハンバーガーメニュー対応

## 静的アセット

| ファイル | 用途 | サイズ |
|---------|------|--------|
| `japan-prefectures.topojson` | 日本地図のジオメトリデータ | 47都道府県の境界線 |
