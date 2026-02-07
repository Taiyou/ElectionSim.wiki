# ElectionSim - 衆議院選挙AI予測ダッシュボード

**複数のAIエージェントを活用した日本の衆議院選挙予測システム**

## 概要

本プロジェクトは、3つのAIモデル（Perplexity・Grok・Claude）をOpenRouter API経由で連携させ、日本の衆議院選挙（小選挙区289 + 比例代表176 = 全465議席）の当選予測を行うフルスタックWebアプリケーションです。

ニュース・SNS・YouTube等の多角的なデータソースと、12種類の有権者ペルソナモデルを組み合わせ、都道府県・選挙区レベルの詳細な分析を提供します。

## 主な特徴

| 機能 | 説明 |
|------|------|
| **マルチAI分析** | Perplexity（ニュース）+ Grok（SNS）+ Claude（統合判断）の3段階パイプライン |
| **全465議席対応** | 小選挙区289 + 比例代表11ブロック176議席 |
| **自動予測** | 1日3回（8:00, 12:00, 20:00 JST）自動実行 |
| **有権者ペルソナ** | 12種類の有権者類型（都市部若年層〜高齢年金生活者等）に基づく分析 |
| **地図可視化** | 都道府県別の勢力図をインタラクティブ地図で表示 |
| **YouTube分析** | 政党関連チャンネルの動画・感情分析 |
| **ニュース・世論調査** | メディア報道量・論調・政党支持率の追跡 |
| **予測モデル比較** | 本システムと外部予測モデルの比較表示 |
| **予測履歴** | 時系列での予測変動追跡 |

## 対応政党（13政党）

自由民主党 / 立憲民主党 / 日本維新の会 / 国民民主党 / 日本共産党 / れいわ新選組 / 参政党 / 減税日本 / 日本保守党 / 社会民主党 / チームみらい / 諸派 / 無所属

## 技術スタック

| レイヤー | 技術 |
|---------|------|
| フロントエンド | Next.js 14, React 18, TypeScript 5.6, Tailwind CSS 3.4, Recharts 2.13, react-simple-maps 3.0 |
| バックエンド | Python 3.9+, FastAPI, SQLAlchemy 2.0 (async), APScheduler 3.10, Pydantic 2.5 |
| データベース | PostgreSQL 16（本番）/ SQLite（開発） |
| AI連携 | OpenRouter API → Perplexity (sonar-pro), Grok (grok-3), Claude (claude-sonnet) |
| インフラ | Docker, Docker Compose |
| データ | 総務省統計・選挙データ、国勢調査、有権者ペルソナCSV/JSON |

## Wiki 目次

- [[システムアーキテクチャ|Architecture]] - 全体構成図・データフロー
- [[バックエンド詳細|Backend]] - FastAPI、データモデル、サービス層
- [[フロントエンド詳細|Frontend]] - Next.js ページ・コンポーネント・チャート構成
- [[AI予測パイプライン|AI-Pipeline]] - マルチAI分析の仕組み
- [[APIリファレンス|API-Reference]] - 全エンドポイント一覧
- [[データ・ペルソナ|Data-and-Personas]] - 有権者ペルソナ・選挙区データ・データソース
- [[実験バージョン管理|Experiment-Versioning]] - 実験のバージョン管理・比較・実選挙結果との検証
- [[セットアップガイド|Setup-Guide]] - 環境構築・起動手順

## クイックスタート

```bash
# リポジトリをクローン
git clone https://github.com/Taiyou/ElectionSim.git
cd ElectionSim

# 環境変数を設定
cp .env.example .env
# .env を編集して OPENROUTER_API_KEY を設定

# Docker Compose で起動
docker compose up -d

# アクセス
# フロントエンド: http://localhost:3000
# バックエンドAPI: http://localhost:8000/docs
```

## 画面一覧

| ページ | パス | 説明 |
|--------|------|------|
| ダッシュボード | `/` | 議席予測・接戦区・統計サマリー |
| 接戦区一覧 | `/battleground` | 信頼度が低い選挙区 |
| 選挙区詳細 | `/district/[id]` | 個別予測・候補者・履歴 |
| 比例代表 | `/proportional` | 11ブロック別議席配分 |
| 地図 | `/map` | 都道府県別インタラクティブ勢力図 |
| ニュース | `/news` | ニュース・世論調査・報道量推移 |
| YouTube | `/youtube` | チャンネル・動画・感情分析 |
| ペルソナ | `/personas` | 有権者類型・人口統計・政治傾向 |
| モデル比較 | `/models` | 外部予測モデルとの比較 |
| 仕組み解説 | `/how-it-works` | システム動作説明 |
