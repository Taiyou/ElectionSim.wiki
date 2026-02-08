# 天気API統合 (WeatherService)

## 概要

シミュレーションにおける天気データを、ハードコード値からリアルタイム天気APIに切り替えるモジュール。
Open-Meteo JMA API（気象庁モデル）を使用し、47都道府県の天気データを取得して投票率修正値とLLMプロンプト用の日本語天気説明を自動生成する。

## データフロー

```
[シミュレーション開始]
       │
       ▼
[WeatherService.fetch_all_prefectures()]
  Open-Meteo JMA API → 47都道府県の天気を一括取得
  └→ フォールバック: OpenWeatherMap → 静的データ
       │
       ▼
[weather_cache（都道府県コード → PrefectureWeather）]
       │
       ├─→ [ペルソナ生成] turnout_modifier → 投票確率に加算
       ├─→ [LLMプロンプト] weather_description_ja → "天候予報: ..." に埋め込み
       └─→ [メタデータ保存] export_weather_data() → metadata.json
```

## PrefectureWeather データ構造

```python
@dataclass
class PrefectureWeather:
    prefecture_code: str        # "01"（北海道）〜 "47"（沖縄）
    prefecture_name: str        # "北海道"
    temperature: float          # 摂氏（°C）
    precipitation_mm: float     # 降水量（mm/日）
    snowfall_cm: float          # 降雪量（cm/日）
    wind_speed_kmh: float       # 最大風速（km/h）
    weather_description_ja: str # "気温-3°C、大雪・強烈な寒さ"
    turnout_modifier: float     # -0.15 〜 +0.03
    source: str                 # "open-meteo" | "openweathermap" | "static"
```

## WeatherService 初期化

```python
from backend.app.services.simulation.weather_service import WeatherService

ws = WeatherService(
    provider="open-meteo",            # "open-meteo" | "openweathermap" | "static"
    openweathermap_api_key="",        # OWM利用時のみ必要
    target_date="2026-02-08",         # None = 当日
    cache_ttl_minutes=60,             # キャッシュ有効期間
)
```

## 主要メソッド

| メソッド | 説明 |
|---------|------|
| `await fetch_all_prefectures()` | 全47都道府県の天気を取得・キャッシュ |
| `get_weather_for_district(district_id)` | 選挙区ID → PrefectureWeather |
| `get_modifier_for_district(district_id)` | 選挙区ID → 投票率修正値 (float) |
| `get_description_for_district(district_id)` | 選挙区ID → 日本語天気説明 (str) |
| `export_weather_data()` | メタデータ保存用の辞書を返す |

## 投票率修正値の算出ロジック

天気条件から複合的に修正値を算出する。複数の要因が重なる場合は加算される。

### 降雪（最も強い影響）

| 降雪量 | 修正値 |
|--------|--------|
| 20cm以上 | -0.12 |
| 10cm以上 | -0.08 |
| 5cm以上 | -0.05 |
| 0cm超 | -0.02 |

### 降水量

| 降水量 | 修正値 |
|--------|--------|
| 50mm以上 | -0.08 |
| 20mm以上 | -0.05 |
| 10mm以上 | -0.03 |
| 5mm以上 | -0.01 |

### 気温

| 気温 | 修正値 |
|------|--------|
| -5°C以下 | -0.05 |
| 0°C以下 | -0.03 |
| 35°C以上 | -0.04 |
| 30°C以上 | -0.02 |

### 風速

| 風速 | 修正値 |
|------|--------|
| 50km/h以上 | -0.03 |
| 30km/h以上 | -0.01 |

### 穏やかな天候ボーナス

降水なし・降雪なし・10-25°C・風速20km/h未満 の場合: **+0.02**

最終値は **-0.15 〜 +0.03** の範囲にクランプされる。

## 日本語天気説明の自動生成

天気条件に応じて自動的に日本語の説明を生成し、LLMプロンプトに埋め込む。

```
気温{X}°C、{条件1}・{条件2}
```

### 条件マッピング例

| 条件 | 出力 |
|------|------|
| 降雪 20cm以上 | 大雪 |
| 降雪 10cm以上 | 積雪あり |
| 気温 -5°C以下 | 強烈な寒さ |
| 気温 0°C以下 | 厳しい冷え込み |
| 気温 35°C以上 | 猛暑 |
| 降水 50mm以上 | 大雨 |
| 風速 50km/h以上 | 暴風 |
| 条件なし & 20°C以上 | 晴れ・穏やか |
| 条件なし & 20°C未満 | 曇り・穏やか |

**実際の出力例**（2026-02-08）:
- 北海道: `気温-8°C、積雪あり・小雨・強烈な寒さ`
- 秋田: `気温-3°C、小雪・小雨・厳しい冷え込み`
- 東京: `気温0°C、小雪・小雨・厳しい冷え込み`
- 大阪: `気温2°C、小雪`
- 沖縄: `気温11°C、曇り・穏やか`

## 3段階フォールバック

```
1. Open-Meteo JMA API（APIキー不要）
   ├─ 成功 → PrefectureWeather を返す
   └─ 失敗 ↓
2. OpenWeatherMap（APIキーが設定されている場合）
   ├─ 成功 → PrefectureWeather を返す
   └─ 失敗 ↓
3. 静的データ（既存のハードコード値と同等）
   └─ 必ず成功 → 後方互換
```

### 静的データの定義

| 都道府県コード | 地域 | 修正値 | 天気説明 |
|---------------|------|--------|----------|
| 01,02,05,06,15,16,17,18 | 大雪地域 | -0.10 | 大雪・強烈寒波 |
| 03,04,07,20,31,32 | 中程度の雪 | -0.05 | 積雪・寒波 |
| その他 | 一般 | 0.00 | 曇り |

## 設定方法

### 環境変数

| 変数名 | デフォルト | 説明 |
|--------|-----------|------|
| `WEATHER_API_PROVIDER` | `open-meteo` | 天気プロバイダー |
| `OPENWEATHERMAP_API_KEY` | (空) | OWM APIキー |
| `WEATHER_TARGET_DATE` | (空=当日) | 対象日 (YYYY-MM-DD) |

### docker-compose.yml

```yaml
backend:
  environment:
    WEATHER_API_PROVIDER: ${WEATHER_API_PROVIDER:-open-meteo}
    OPENWEATHERMAP_API_KEY: ${OPENWEATHERMAP_API_KEY:-}
    WEATHER_TARGET_DATE: ${WEATHER_TARGET_DATE:-}
```

### CLI引数（実験スクリプト）

```bash
# Open-Meteo（デフォルト、推奨）
python scripts/run_v10a_demographic.py --weather-provider open-meteo

# 静的データ（APIなし、既存動作と完全互換）
python scripts/run_v10a_demographic.py --weather-provider static

# OpenWeatherMap
OPENWEATHERMAP_API_KEY=xxx python scripts/run_v10a_demographic.py --weather-provider openweathermap
```

### SimulationEngine

```python
engine = SimulationEngine(
    seed=42,
    weather_provider="open-meteo",  # デフォルト
)
engine.fetch_weather()  # 47都道府県の天気を取得
```

### REST API

```json
POST /api/v1/simulation/run
{
  "seed": 42,
  "personas_per_district": 100,
  "weather_provider": "open-meteo"
}
```

## Open-Meteo JMA API 仕様

| 項目 | 値 |
|------|---|
| エンドポイント | `https://api.open-meteo.com/v1/jma` |
| 認証 | 不要（APIキーなし） |
| モデル | JMA MSM / GSM |
| 取得パラメータ | `temperature_2m_max/min`, `precipitation_sum`, `snowfall_sum`, `wind_speed_10m_max` |
| タイムゾーン | Asia/Tokyo |
| レート制限 | 10,000 calls/day (non-commercial) |

## 関連ファイル

| ファイル | 役割 |
|---------|------|
| `backend/app/services/simulation/weather_service.py` | WeatherServiceクラス本体 |
| `backend/app/data/prefecture_coordinates.json` | 47都道府県の緯度経度（県庁所在地） |
| `backend/app/services/simulation/engine.py` | WeatherService統合・天気キャッシュ管理 |
| `backend/app/services/simulation/demographic_persona_generator.py` | `weather_modifier_override`パラメータ |
| `backend/app/services/simulation/persona_generator.py` | 同上 |
| `backend/app/services/simulation/prompts.py` | 動的天気説明のプロンプト埋め込み |
| `backend/app/schemas/simulation.py` | `weather_provider`フィールド |
| `scripts/run_v10a_demographic.py` | `--weather-provider` CLI引数 |
