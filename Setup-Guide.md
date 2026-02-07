# セットアップガイド

## 前提条件

- **Docker** & **Docker Compose** (推奨)
- または、以下の個別インストール:
  - Python 3.12+
  - Node.js 18+
  - PostgreSQL 16（本番）/ SQLite（開発）
- **OpenRouter APIキー** ([openrouter.ai](https://openrouter.ai) で取得)

---

## Docker Compose で起動（推奨）

### 1. リポジトリをクローン

```bash
git clone https://github.com/Taiyou/replication-horiemonAI.git
cd replication-horiemonAI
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

| 変数名 | 必須 | デフォルト | 説明 |
|--------|------|-----------|------|
| `DATABASE_URL` | - | `sqlite+aiosqlite:///./election_ai.db` | DB接続文字列 |
| `OPENROUTER_API_KEY` | **必須** | - | OpenRouter APIキー |
| `OPENROUTER_BASE_URL` | - | `https://openrouter.ai/api/v1` | OpenRouter エンドポイント |
| `PERPLEXITY_MODEL` | - | `perplexity/sonar-pro` | ニュース分析モデル |
| `GROK_MODEL` | - | `x-ai/grok-3` | SNS分析モデル |
| `CLAUDE_MODEL` | - | `anthropic/claude-sonnet-4` | 統合分析モデル |
| `PARALLEL_PREFECTURES` | - | `5` | 同時処理都道府県数 |
| `SCHEDULE_HOURS` | - | `8,12,20` | 定期実行時刻 (JST) |
| `API_RATE_LIMIT_PER_MINUTE` | - | `30` | APIレートリミット/分 |
| `MAX_RETRIES` | - | `3` | リトライ回数 |
| `CORS_ORIGINS` | - | `http://localhost:3000,...` | 許可オリジン |

---

## トラブルシューティング

### DBマイグレーションエラー
```bash
# テーブルを再作成（開発環境のみ）
docker compose exec backend python -c "from app.db.session import engine; import asyncio; asyncio.run(engine.dispose())"
```

### APIキーが認識されない
- `.env` ファイルがプロジェクトルートにあることを確認
- Docker Compose を使う場合は `docker compose down && docker compose up -d` で再起動

### フロントエンドがバックエンドに接続できない
- `NEXT_PUBLIC_API_URL` が正しく設定されているか確認
- バックエンドが起動しているか `http://localhost:8000/api/v1/health` で確認
