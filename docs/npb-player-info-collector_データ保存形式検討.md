# データ保存形式検討

| 項目 | 内容 |
|------|------|
| ドキュメントID | npb-player-info-collector_データ保存形式検討 |
| 作成日 | 2026-05-14 |
| 関連資料 | npb-player-info-collector_選手情報取得項目一覧.md |

---

## 1. データ構造の整理

取得データを関係性で分類すると、以下の3パターンに分かれる。

| パターン | 説明 | 該当セクション |
|---------|------|--------------|
| **1:1** | 選手×シーズン で1行 | プロフィール、打撃成績、投手成績、得点圏成績 |
| **1:少** | 選手×シーズン×区分 で数行 | 対左右別（2行）、塁状況別（8行）、ゾーン別（18行）、打球方向（5行） |
| **1:多** | 選手×シーズン×可変数 で複数行 | 対チーム別、球場別、月別、カウント別、球種別、年度別通算 |

全セクションを通じて **`player_id`（選手ID）が共通キー** となる。

---

## 2. 保存形式の候補比較

| 形式 | 人間可読 | Pandas互換 | Excel互換 | 複数テーブル | クエリ | 推奨度 |
|------|---------|-----------|----------|-------------|--------|--------|
| **CSV（複数ファイル）** | ◎ | ◎ | ◎ | △（ファイル分散） | △ | ◯ |
| **SQLite** | △（要ツール） | ◎ | △（要変換） | ◎（1ファイル） | ◎ | ◎ |
| **JSON（選手ごと）** | ◯ | △（要変換） | ✕ | ◯（ネスト） | ✕ | △ |
| **Parquet（複数ファイル）** | ✕ | ◎ | ✕ | △（ファイル分散） | △ | △ |

---

## 3. 推奨形式：SQLite（主）＋ CSV（副）

### 3.1 推奨理由

- 全19テーブルを **1つの `.db` ファイル** に格納できる
- `player_id` を外部キーとして各テーブルをJOINできる
- `pandas.read_sql()` で直接 DataFrame に読み込み可能
- 必要に応じて `DataFrame.to_csv()` でCSVエクスポート可能
- バックアップ・共有が1ファイルで完結する

### 3.2 CSVを副として併用する理由

- Excel・スプレッドシートで直接確認したい場面に対応
- 試合成績CSVは既存仕様（`{試合ID}_batting_stats.csv` 等）を維持する

---

## 4. SQLiteテーブル構成

### 凡例
- **PK** = 主キー
- **FK** = 外部キー（`players.player_id` 参照）

---

### `players`（基本プロフィール）

| カラム名 | 型 | 制約 | 説明 |
|---------|-----|------|------|
| player_id | TEXT | PK | Yahoo選手ID |
| name_kanji | TEXT | NOT NULL | 選手名（漢字） |
| name_kana | TEXT | | 選手名（カナ） |
| jersey_number | INTEGER | | 背番号 |
| team_name | TEXT | | チーム名 |
| position | TEXT | | ポジション |
| birth_date | TEXT | | 生年月日（YYYY-MM-DD） |
| height_cm | INTEGER | | 身長（cm） |
| weight_kg | INTEGER | | 体重（kg） |
| blood_type | TEXT | | 血液型 |
| pitch_hand | TEXT | | 投球腕（右/左） |
| bat_hand | TEXT | | 打席（右/左） |
| birthplace | TEXT | | 出身地 |
| career | TEXT | | 経歴 |
| draft_year | INTEGER | | ドラフト年 |
| draft_round | INTEGER | | ドラフト順位 |
| pro_years | INTEGER | | プロ通算年数 |
| fetched_at | TEXT | | 取得日時（YYYY-MM-DD HH:MM:SS） |

---

### `player_titles`（獲得タイトル）

| カラム名 | 型 | 制約 | 説明 |
|---------|-----|------|------|
| id | INTEGER | PK (autoincrement) | |
| player_id | TEXT | FK | 選手ID |
| title_code | TEXT | NOT NULL | タイトル略称（本・点・率・優・ベ・ゴ等） |
| title_year | INTEGER | | 受賞年度 |

---

### `batting_stats`（当シーズン打撃成績）

| カラム名 | 型 | 制約 | 説明 |
|---------|-----|------|------|
| player_id | TEXT | PK, FK | 選手ID |
| season | INTEGER | PK | シーズン年度 |
| games | INTEGER | | 試合数 |
| plate_appearances | INTEGER | | 打席数 |
| at_bats | INTEGER | | 打数 |
| hits | INTEGER | | 安打 |
| doubles | INTEGER | | 二塁打 |
| triples | INTEGER | | 三塁打 |
| home_runs | INTEGER | | 本塁打 |
| total_bases | INTEGER | | 塁打 |
| rbi | INTEGER | | 打点 |
| runs | INTEGER | | 得点 |
| strikeouts | INTEGER | | 三振 |
| walks | INTEGER | | 四球 |
| hit_by_pitch | INTEGER | | 死球 |
| sacrifice_hits | INTEGER | | 犠打 |
| sacrifice_flies | INTEGER | | 犠飛 |
| stolen_bases | INTEGER | | 盗塁 |
| caught_stealing | INTEGER | | 盗塁死 |
| double_plays | INTEGER | | 併殺打 |
| errors | INTEGER | | 失策 |
| batting_avg | REAL | | 打率 |
| on_base_pct | REAL | | 出塁率 |
| slugging_pct | REAL | | 長打率 |
| ops | REAL | | OPS |
| avg_risp | REAL | | 得点圏打率 |

---

### `pitching_stats`（当シーズン投手成績）

| カラム名 | 型 | 制約 | 説明 |
|---------|-----|------|------|
| player_id | TEXT | PK, FK | 選手ID |
| season | INTEGER | PK | シーズン年度 |
| era | REAL | | 防御率 |
| games | INTEGER | | 登板数 |
| games_started | INTEGER | | 先発数 |
| complete_games | INTEGER | | 完投 |
| shutouts | INTEGER | | 完封 |
| no_bb_games | INTEGER | | 無四球 |
| quality_starts | INTEGER | | QS |
| wins | INTEGER | | 勝利 |
| losses | INTEGER | | 敗戦 |
| holds | INTEGER | | ホールド |
| hold_points | INTEGER | | HP |
| saves | INTEGER | | セーブ |
| win_pct | REAL | | 勝率 |
| innings_pitched | REAL | | 投球回 |
| batters_faced | INTEGER | | 打者数 |
| hits_allowed | INTEGER | | 被安打 |
| hr_allowed | INTEGER | | 被本塁打 |
| strikeouts | INTEGER | | 奪三振 |
| k_per_9 | REAL | | 奪三振率 |
| walks | INTEGER | | 与四球 |
| hbp | INTEGER | | 与死球 |
| wild_pitches | INTEGER | | 暴投 |
| balks | INTEGER | | ボーク |
| runs_allowed | INTEGER | | 失点 |
| earned_runs | INTEGER | | 自責点 |
| qs_pct | REAL | | QS率 |
| batting_avg_against | REAL | | 被打率 |
| k_bb_ratio | REAL | | K/BB |
| whip | REAL | | WHIP |

---

### 条件別成績テーブル（共通構造）

以下のテーブルは `batting_stats` と同じ打撃項目カラムを持ち、区分キーが異なる。

| テーブル名 | PK（区分キー） | 説明 |
|-----------|-------------|------|
| `batting_vs_pitcher_hand` | player_id, season, pitcher_hand | 対左右投手別 |
| `batting_vs_team` | player_id, season, opponent_team | 対チーム別打撃 |
| `batting_by_stadium` | player_id, season, stadium | 球場別打撃 |
| `batting_by_count` | player_id, season, ball_strike_count | カウント別 |
| `batting_by_runners` | player_id, season, runner_situation | 塁状況別 |
| `batting_risp` | player_id, season | 得点圏成績 |
| `career_batting` | player_id, season, team_name | 年度別通算打撃 |

---

### 条件別成績テーブル（投手・共通構造）

以下のテーブルは `pitching_stats` と同じ投手項目カラムを持つ。

| テーブル名 | PK（区分キー） | 説明 |
|-----------|-------------|------|
| `pitching_monthly` | player_id, season, month | 月別投手成績 |
| `pitching_vs_batter_hand` | player_id, season, batter_hand | 対左右打者別 |
| `pitching_vs_team` | player_id, season, opponent_team | 対チーム別投手 |
| `pitching_by_stadium` | player_id, season, stadium | 球場別投手 |
| `career_pitching` | player_id, season, team_name | 年度別通算投手 |

---

### `pitch_type_data`（球種別投球データ）

| カラム名 | 型 | 説明 |
|---------|-----|------|
| player_id | TEXT | PK, FK |
| season | INTEGER | PK |
| pitch_type | TEXT | PK（球種名） |
| max_speed_kmh | INTEGER | 最高球速 |
| avg_speed_kmh | REAL | 平均球速 |
| usage_pct_total | REAL | 投球割合（全体） |
| usage_pct_vs_left | REAL | 投球割合（対左） |
| usage_pct_vs_right | REAL | 投球割合（対右） |
| strikeouts | INTEGER | 奪三振数 |
| strikeout_pct | REAL | 奪三振割合 |
| whiff_rate | REAL | 空振り率 |
| batting_avg_against | REAL | 被打率 |
| hr_allowed | INTEGER | 被本塁打数 |

---

### `zone_data`（ゾーン別データ）

| カラム名 | 型 | 説明 |
|---------|-----|------|
| player_id | TEXT | PK, FK |
| season | INTEGER | PK |
| data_type | TEXT | PK（`batting` / `pitching`） |
| hand | TEXT | PK（対象の投球腕 or 打席: `左` / `右`） |
| zone_id | INTEGER | PK（1〜9） |
| plate_appearances | INTEGER | 打数 or 被打数 |
| hits | INTEGER | 安打 or 被安打 |
| avg | REAL | 打率 or 被打率 |
| home_runs | INTEGER | 本塁打 or 被本塁打 |
| strikeouts | INTEGER | 三振 or 奪三振 |

---

### `hit_direction`（打球方向データ）

| カラム名 | 型 | 説明 |
|---------|-----|------|
| player_id | TEXT | PK, FK |
| season | INTEGER | PK |
| direction | TEXT | PK（`レフト` / `レフトセンター` / `センター` / `ライトセンター` / `ライト`） |
| hit_pct | REAL | 打球割合（%） |
| home_runs | INTEGER | 本塁打数 |

---

## 5. ファイル配置

```
npb-baseball-stats/
└── data/
    ├── npb_players.db          # SQLite（全テーブル統合）
    └── csv/                    # CSVエクスポート先（必要時のみ生成）
        ├── players.csv
        ├── batting_stats.csv
        ├── pitching_stats.csv
        └── ...
```

---

## 6. Pandasでの利用例

```python
import sqlite3
import pandas as pd

conn = sqlite3.connect("data/npb_players.db")

# 選手プロフィールと当シーズン打撃成績を結合
df = pd.read_sql("""
    SELECT p.name_kanji, p.team_name, b.*
    FROM batting_stats b
    JOIN players p ON b.player_id = p.player_id
    WHERE b.season = 2026
    ORDER BY b.batting_avg DESC
""", conn)

# ゾーン別データをピボット
zone_df = pd.read_sql("""
    SELECT * FROM zone_data
    WHERE player_id = '2000051' AND season = 2026 AND data_type = 'batting'
""", conn)

conn.close()
```

---

## 7. 判断サマリー

| 観点 | 判断 |
|------|------|
| 主保存形式 | **SQLite**（全19テーブルを1ファイルに集約） |
| 副保存形式 | **CSV**（Excelでの確認・外部共有が必要な場合） |
| ファイルパス | `data/npb_players.db` |
| 共通キー | `player_id`（全テーブル） |
| 複合PKの基本形 | `player_id + season`（成績テーブル） |
| 条件付きセクション | テーブルにレコードなし＝セクション非表示、として自然に扱える |
