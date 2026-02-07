# セットアップガイド

## 前提条件

- **Docker** & **Docker Compose** (推奨)
- または、以下の個別インストール:
  - Python 3.9+
  - Node.js 18+
  - PostgreSQL 16（本番）/ SQLite（開発）
- **OpenRouter APIキー** ([openrouter.ai](https://openrouter.ai) で取得)

---

## Docker Compose で起動（推奨）

### 1. リポジトリをクローン

```bash
git clone https://github.com/Taiyou/ElectionSim.git
cd ElectionSim
```

### 2. 環境変数を設定

```bash
cp .env.example .env
```

`.env` ファイルを編集し、`OPENROUTER_API_KEY` を設定:

```
OPENROUTER_API_KEY=sk-or-v1-your-actual-key-here
```

### 3. 起動

```bash
docker compose up -d
```

3つのサービスが起動します:

| サービス | ポート | 説明 |
|---------|--------|------|
| `db` | 5432 | PostgreSQL 16 |
| `backend` | 8000 | FastAPI バックエンド |
| `frontend` | 3000 | Next.js フロントエンド |

### 4. アクセス

- **ダッシュボード**: http://localhost:3000
- **API (Swagger UI)**: http://localhost:8000/docs
- **ヘルスチェック**: http://localhost:8000/api/v1/health

### 5. 初回データ確認

起動時にバックエンドが自動的に以下を実行します:

1. データベーステーブル作成
2. 政党マスター（13政党）シード
3. 比例ブロック（11ブロック）シード
4. 選挙区（289区）+ 候補者（1,100+名）シード
5. YouTube / ニュースデータシード

---

## ローカル開発（Docker不使用）

### バックエンド

```bash
cd backend

# Python仮想環境を作成
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# 依存関係をインストール
pip install -e ".[dev]"

# 環境変数を設定（SQLite開発モード）
export DATABASE_URL="sqlite+aiosqlite:///./election_ai.db"
export OPENROUTER_API_KEY="sk-or-v1-your-key"

# サーバー起動
uvicorn app.main:app --reload --port 8000
```

### フロントエンド

```bash
cd frontend

# 依存関係をインストール
npm install

# 環境変数を設定
echo "NEXT_PUBLIC_API_URL=http://localhost:8000/api/v1" > .env.local

# 開発サーバー起動
npm run dev
```

ブラウザで http://localhost:3000 にアクセス。

---

## 手動で予測を実行

```bash
# Docker環境
docker compose exec backend python scripts/run_prediction.py

# ローカル環境
cd backend
python scripts/run_prediction.py
```

## 失敗した都道府県の再実行

```bash
python scripts/retry_failed_prefectures.py
```

---

## 環境変数一覧

### 必須

| 変数名 | 説明 |
|--------|------|
| `OPENROUTER_API_KEY` | OpenRouter APIキー（[openrouter.ai](https://openrouter.ai)で取得） |

### オプション（デフォルト値あり）

| 変数名 | デフォルト | 説明 |
|--------|-----------|------|
| `DATABASE_URL` | `sqlite+aiosqlite:///./election_ai.db` | DB接続文字列 |
| `OPENROUTER_BASE_URL` | `https://openrouter.ai/api/v1` | OpenRouterエンドポイント |
| `PERPLEXITY_MODEL` | `perplexity/sonar-pro` | ニュース分析モデル |
| `GROK_MODEL` | `x-ai/grok-3` | SNS分析モデル |
| `CLAUDE_MODEL` | `anthropic/claude-sonnet-4` | 統合分析モデル |
| `PARALLEL_PREFECTURES` | `5` | 同時処理都道府県数 |
| `SCHEDULE_HOURS` | `8,12,20` | 定期実行時刻 (JST, カンマ区切り) |
| `API_RATE_LIMIT_PER_MINUTE` | `30` | OpenRouter APIレートリミット/分 |
| `MAX_RETRIES` | `3` | API呼出リトライ回数 |
| `CORS_ORIGINS` | `http://localhost:3000,...` | 許可オリジン |
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000/api/v1` | フロントエンドのAPI接続先 |

---

## Docker Compose 構成

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
      POSTGRES_DB: election_ai
    ports: ["5432:5432"]

  backend:
    build: ./backend
    ports: ["8000:8000"]
    environment:
      DATABASE_URL: postgresql+asyncpg://user:password@db:5432/election_ai
      OPENROUTER_API_KEY: ${OPENROUTER_API_KEY}
    depends_on: [db]

  frontend:
    build: ./frontend
    ports: ["3000:3000"]
    environment:
      NEXT_PUBLIC_API_URL: http://backend:8000/api/v1
    depends_on: [backend]
```

---

## スクリプト一覧

| スクリプト | 場所 | 説明 |
|-----------|------|------|
| `run_prediction.py` | `scripts/` | 予測パイプラインの手動実行 |
| `retry_failed_prefectures.py` | `scripts/` | 失敗した都道府県の再実行 |
| `generate_districts.py` | `scripts/` | 選挙区データ生成（候補者CSV → JSON） |

---

## トラブルシューティング

### バックエンドが起動しない

```bash
# ログを確認
docker compose logs backend

# ヘルスチェック
curl http://localhost:8000/api/v1/health
```

### DBマイグレーションエラー

```bash
# テーブルを再作成（開発環境のみ）
# SQLiteの場合: election_ai.db を削除して再起動
rm backend/election_ai.db
docker compose restart backend
```

### APIキーが認識されない

- `.env` ファイルがプロジェクトルートにあることを確認
- Docker Compose を使う場合は再起動: `docker compose down && docker compose up -d`
- キーが `sk-or-v1-` で始まることを確認

### フロントエンドがバックエンドに接続できない

- `NEXT_PUBLIC_API_URL` が正しく設定されているか確認
- バックエンドが起動しているか `http://localhost:8000/api/v1/health` で確認
- CORS設定を確認（`CORS_ORIGINS`）

### 予測実行が途中で止まる

- OpenRouter APIキーの残高・クォータを確認
- `MAX_RETRIES` を増やす（デフォルト: 3）
- `PARALLEL_PREFECTURES` を減らしてAPI負荷を軽減
- 失敗分は `retry_failed_prefectures.py` で再実行

### 地図が表示されない

- `frontend/public/japan-prefectures.topojson` が存在するか確認
- `react-simple-maps` パッケージがインストールされているか確認: `npm ls react-simple-maps`

### ビルドエラー

```bash
# フロントエンドのビルド
cd frontend && npm run build

# 型チェック
npx tsc --noEmit
```
