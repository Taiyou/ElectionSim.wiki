# 衆議院選挙AI予測ダッシュボード

**複数のAIエージェントを活用した日本の衆議院選挙予測システム**

## 概要

本プロジェクトは、3つのAIモデル（Perplexity・Grok・Claude）をOpenRouter API経由で連携させ、日本の衆議院選挙（小選挙区289 + 比例代表176 = 全465議席）の当選予測を行うフルスタックWebアプリケーションです。

### 主な特徴

- **マルチAIエージェント分析**: ニュース分析（Perplexity）、SNS世論分析（Grok）、統合判定（Claude）の3段階パイプライン
- **全選挙区カバー**: 47都道府県の全小選挙区 + 11比例ブロックに対応
- **リアルタイムダッシュボード**: 議席予測、接戦区、信頼度分布をビジュアルに表示
- **自動定期実行**: 1日3回（8時・12時・20時 JST）自動で予測を更新
- **予測履歴追跡**: 予測の変遷を時系列で記録・表示

## 技術スタック

| レイヤー | 技術 |
|---------|------|
| フロントエンド | Next.js 14, React 18, TypeScript, Tailwind CSS, Recharts |
| バックエンド | Python 3.12, FastAPI, SQLAlchemy 2.0 (async) |
| データベース | PostgreSQL 16（本番）/ SQLite（開発） |
| AI連携 | OpenRouter API → Perplexity, Grok, Claude |
| インフラ | Docker, Docker Compose |

## Wiki 目次

- [[システムアーキテクチャ|Architecture]] - 全体構成図・データフロー
- [[バックエンド詳細|Backend]] - FastAPI、データモデル、サービス層
- [[フロントエンド詳細|Frontend]] - Next.js、コンポーネント構成、画面仕様
- [[AI予測パイプライン|AI-Pipeline]] - マルチAI分析の仕組み
- [[APIリファレンス|API-Reference]] - エンドポイント一覧
- [[セットアップガイド|Setup-Guide]] - 環境構築・起動手順

## クイックスタート

```bash
# リポジトリをクローン
git clone https://github.com/Taiyou/replication-horiemonAI.git
cd replication-horiemonAI

# 環境変数を設定
cp .env.example .env
# .env を編集して OPENROUTER_API_KEY を設定

# Docker Compose で起動
docker compose up -d

# アクセス
# フロントエンド: http://localhost:3000
# バックエンドAPI: http://localhost:8000/docs
```
