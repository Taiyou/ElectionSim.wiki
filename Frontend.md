# フロントエンド詳細

## 技術構成

- **Next.js 14.2** (App Router)
- **React 18.3** + **TypeScript 5.6**
- **Tailwind CSS 3.4** (スタイリング)
- **Recharts 2.13** (グラフ・チャート)
- **react-simple-maps 3.0** (地図表示)
- **SWR 2.2** (データフェッチ)

## ページ構成

| パス | ページ | 説明 |
|------|--------|------|
| `/` | ダッシュボード | 議席予測サマリー、接戦区トップ |
| `/battleground` | 接戦区一覧 | 信頼度が低い選挙区のリスト |
| `/proportional` | 比例代表 | 11ブロック別の議席配分予測 |
| `/how-it-works` | 仕組み解説 | システムの動作説明 |
| `/district/[id]` | 選挙区詳細 | 個別選挙区の予測・履歴 |

## コンポーネント構成

```
src/
├── app/
│   ├── layout.tsx              # ルートレイアウト
│   ├── page.tsx                # ダッシュボード
│   ├── battleground/page.tsx   # 接戦区一覧
│   ├── proportional/page.tsx   # 比例代表
│   ├── how-it-works/page.tsx   # 解説ページ
│   └── district/[id]/page.tsx  # 選挙区詳細
├── components/
│   ├── layout/
│   │   ├── Header.tsx          # ナビゲーションヘッダー
│   │   └── Footer.tsx          # フッター
│   ├── charts/
│   │   ├── SeatChart.tsx       # 議席分布バーチャート
│   │   ├── ConfidenceChart.tsx # 信頼度分布チャート
│   │   └── HistoryChart.tsx    # 予測履歴推移チャート
│   └── prediction/
│       ├── PredictionCard.tsx  # 予測カード
│       ├── DistrictList.tsx    # 選挙区リスト
│       └── CandidateRank.tsx   # 候補者順位表示
├── lib/
│   ├── api-client.ts           # APIクライアント
│   └── constants.ts            # 定数（政党カラー等）
└── types/
    └── index.ts                # TypeScript型定義
```

## ダッシュボード画面の構成要素

### 1. 議席予測サマリー
- 全465議席の政党別予測議席数（小選挙区 + 比例）
- 過半数ライン（233議席）の表示
- 接戦区数、信頼度分布

### 2. 議席分布チャート
- Recharts によるバーチャートで政党別議席を可視化
- 政党カラーに対応した色分け

### 3. 接戦区ハイライト
- 信頼度が低い（`low`）選挙区を優先表示
- 各選挙区の予測当選政党、信頼度スコア、分析要約

### 4. 候補者統計
- 候補者総数、現職数、重複立候補数
- 政党別候補者数

## データフェッチ

- **SWR** によるクライアントサイドデータ取得
- **ISR** (Incremental Static Regeneration) で20分間隔のキャッシュ更新
- バックエンドAPI (`/api/v1/*`) への RESTful通信

## レスポンシブデザイン

- Tailwind CSS のグリッドシステムによるレスポンシブレイアウト
- モバイル・タブレット・デスクトップ対応
