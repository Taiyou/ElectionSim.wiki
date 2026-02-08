# アーカイブ・再現性

実験データの保存・管理・再現手順について。

## 概要

全実験データ・マスターデータ・コード・環境情報を統合アーカイブとして保存し、事後的な再現を可能にする。

2つのレベルの再現性を提供:
- **完全再現**: ルールベース実験（v1〜v3c）はシード固定で決定的に再現可能
- **条件再現**: LLM実験（v4以降）は同一条件での再実行が可能（結果は非決定的）

## アーカイブ作成

```bash
# 基本実行
python scripts/create_archive.py

# タグ付き
python scripts/create_archive.py --tag "pre_election"

# 出力先指定
python scripts/create_archive.py --output-dir /path/to/backup
```

## アーカイブ構成

```
archive/archive_{tag}_{YYYYMMDD_HHMMSS}/
├── INDEX.json                  # 全体インデックス
│                                 - ファイルマニフェスト（SHA-256ハッシュ付き）
│                                 - 実験メタデータ一覧
│                                 - データソース参照情報
│                                 - Git情報・システム情報
├── REPRODUCTION_GUIDE.md       # 再現手順書
├── master_data/                # 全実験共通マスターデータ
│   ├── candidates_parties/     # 候補者（1,120名+）・政党・選挙区
│   ├── persona/                # 15アーキタイプ設定・地域データ
│   └── districts/              # 289選挙区別ペルソナ分布
├── experiments/                # 実験バージョンスナップショット
│   ├── experiment_log.md       # 実験ジャーナル
│   └── v1〜v4a/               # 各バージョンの設定・コード・結果
├── results/                    # 全実験結果（20実験分）
│   ├── experiments/            # 個別実験結果
│   └── aggregated/             # マルチシード集計
├── source_code/                # コードスナップショット
│   ├── backend/                # シミュレーションエンジン・API
│   ├── scripts/                # 実験スクリプト
│   └── git_info.json           # Gitコミット・ブランチ情報
├── environment/                # 環境・依存情報
│   ├── pyproject.toml          # Python依存パッケージ
│   ├── package.json            # Node.js依存パッケージ
│   ├── docker-compose.yml      # コンテナ構成
│   ├── env_sanitized.txt       # 環境変数（APIキー除去済）
│   └── system_info.json        # OS・Python版数等
└── data_sources/               # 外部データソース参照
    ├── data_sources.csv        # 全データ項目の出典一覧
    ├── source_urls.json        # URL付きインデックス
    └── youtube/                # YouTube取得データ
```

## INDEX.json の構造

```json
{
  "archive_info": {
    "name": "archive_pre_election_20260208_110444",
    "created_at": "2026-02-08T11:04:46",
    "tag": "pre_election",
    "project": "ElectionSim - 衆議院選挙AI予測"
  },
  "git": {
    "commit_hash": "cf7efb3a...",
    "branch": "main",
    "has_uncommitted_changes": true
  },
  "statistics": {
    "total_files": 265,
    "total_size_mb": 4.28
  },
  "experiments": [ ... ],
  "data_sources": [ ... ],
  "file_manifest": [
    {
      "path": "master_data/persona/persona_config.json",
      "size_bytes": 9957,
      "sha256": "abc123...",
      "modified": "2026-02-08T02:46:00"
    }
  ]
}
```

## データソース出典管理

全データ項目の出典は `data_sources/data_sources.csv` に記録:

| カテゴリ | 主な出典 | 基準年 |
|---------|---------|--------|
| 人口統計 | 総務省統計局 国勢調査 | 2020 |
| 社会経済 | 厚生労働省 賃金統計、経済センサス | 2021-2023 |
| 政治傾向 | 総務省選挙部、NHK等世論調査 | 2017-2024 |
| 地域課題 | 各都道府県 総合計画 | 2023-2024 |
| ペルソナ設定 | 投票行動研究・政治学文献 | 2024 |
| 選挙区情報 | 総務省 選挙区区割り | 2024 |
| 候補者情報 | 各選挙管理委員会・報道 | 2024 |

## 再現手順

### Step 1: 環境セットアップ

```bash
git clone https://github.com/Taiyou/ElectionSim.git
cd ElectionSim
git checkout <commit_hash>  # INDEX.jsonに記載のコミット

cd backend
pip install -e .
cp ../.env.example .env
# APIキーを設定
```

### Step 2: マスターデータ配置

```bash
cp archive/master_data/candidates_parties/* backend/app/data/
cp archive/master_data/persona/* persona_data/
cp archive/master_data/districts/* persona_data/districts/
```

### Step 3: 実験再実行

```bash
# ルールベース（完全再現可能）
python scripts/run_pilot_simulation.py        # v1
python scripts/run_full_simulation.py         # v2
python scripts/run_v3_experiments.py          # v3a/b/c

# LLMペルソナ（条件再現）
python scripts/run_v4_llm_persona.py          # v4
```

### Step 4: 結果検証

```bash
# 結果の比較
diff results/experiments/<id>/district_results.csv \
     archive/results/experiments/<id>/district_results.csv
```

## ファイル整合性検証

```python
import hashlib, json

with open("archive/INDEX.json") as f:
    index = json.load(f)

for entry in index["file_manifest"]:
    path = f"archive/{entry['path']}"
    expected = entry["sha256"]
    h = hashlib.sha256()
    with open(path, "rb") as f:
        for chunk in iter(lambda: f.read(8192), b""):
            h.update(chunk)
    if h.hexdigest() != expected:
        print(f"[MISMATCH] {path}")
```

## 再現性に関する注意事項

1. **ルールベース実験（v1〜v3c）**: 同一シード・同一コードで完全に再現可能
2. **LLM実験（v4以降）**: Claude等のLLMは同一入力でも異なる出力を返すため、結果は参考値。傾向の比較に使用
3. **APIキー**: `env_sanitized.txt` を参照し、自分のAPIキーを設定
4. **データ基準年**: 2020-2024年の統計データに基づく（`data_sources.csv` 参照）
5. **アーカイブはローカルのみ**: `archive/` は `.gitignore` で除外。リポジトリには含まれない
