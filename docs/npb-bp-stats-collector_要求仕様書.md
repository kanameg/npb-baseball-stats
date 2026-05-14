# プログラム要求仕様書

## 基本情報

| 項目 | 内容 |
|------|------|
| プログラム名 | npb-bp-stats-collector |
| ドキュメント種別 | ソフトウェア要求仕様書（SRS） |
| 作成日 | 2026-05-14 |
| バージョン | 1.0 |
| 参照元 | npb-bp-stats-collector_要求依頼書.md |

---

## 1. 目的・スコープ

### 1.1 目的

Yahoo! スポーツナビ（`https://baseball.yahoo.co.jp/npb/`）の NPB 試合成績ページをスクレイピングし、打者・投手の個人成績データを収集して CSV ファイルに出力する。

### 1.2 スコープ

| 対象 | 内容 |
|------|------|
| IN | 1試合分の打者成績・投手成績の取得とCSV出力 |
| OUT | 複数試合の一括取得、シーズン集計、DB保存 |

---

## 2. システム構成

### 2.1 使用技術

| 種別 | 内容 |
|------|------|
| 言語 | Python 3.x（メイン処理）、Bash（実行スクリプト） |
| ライブラリ | requests, BeautifulSoup4, pandas, lxml |
| 動作環境 | Linux / macOS |

### 2.2 依存パッケージ（requirements.txt）

```
requests
beautifulsoup4
pandas
lxml
```

### 2.3 ディレクトリ構成

```
npb-baseball-stats/
├── .devcontainer/
│   ├── Dockerfile
│   └── devcontainer.json
├── .gitignore
├── requirements.txt
├── npb-bp-stats-collector.sh   # Bash実行スクリプト（エントリポイント）
├── data/                       # CSV出力先
├── docs/                       # ドキュメント類
├── logs/                       # ログファイル出力先
├── src/
│   ├── npb_bp_scraper.py       # メインスクレイピング処理
│   ├── npb_bp_parser.py        # HTML解析・データ整形
│   └── npb_bp_exporter.py      # CSV出力処理
├── tests/
│   ├── test_npb_bp_scraper.py
│   ├── test_npb_bp_parser.py
│   └── test_npb_bp_exporter.py
└── tmp/                        # 一時ファイル
```

---

## 3. モジュール仕様

### 3.1 npb-bp-stats-collector.sh（エントリポイント）

**役割:** 引数バリデーションと Python スクリプトの呼び出し

**処理フロー:**

```
1. 引数チェック（試合IDが指定されているか）
2. 試合IDの形式バリデーション（数字10桁）
3. src/npb_bp_scraper.py を呼び出す
4. 終了コードを返す
```

**引数:**

| 引数 | 型 | 必須 | 説明 |
|------|----|------|------|
| $1 | 文字列 | 必須 | 試合ID（例: `2021038623`） |

**終了コード:**

| コード | 意味 |
|--------|------|
| 0 | 正常終了 |
| 1 | 引数エラー |
| 2 | スクレイピングエラー |
| 3 | ファイル出力エラー |

---

### 3.2 npb_bp_scraper.py（スクレイピング処理）

**役割:** 指定URLへのHTTPリクエストとHTMLの取得

**関数仕様:**

#### `fetch_html(game_id: str) -> str`

| 項目 | 内容 |
|------|------|
| 入力 | 試合ID文字列 |
| 出力 | HTML文字列 |
| 例外 | `ConnectionError`（リトライ上限超過時）、`ValueError`（404等） |

**処理詳細:**

- 対象URL: `https://baseball.yahoo.co.jp/npb/game/{game_id}/stats`
- タイムアウト: 10秒
- リトライ: 最大3回、リトライ間隔 2秒
- User-Agent: `Mozilla/5.0 (compatible; npb-bp-stats-collector/1.0)`
- リクエスト前に 1〜3秒のランダムウェイトを挿入する

---

### 3.3 npb_bp_parser.py（HTML解析・データ整形）

**役割:** 取得したHTMLから成績データを抽出し、構造化する

#### `parse_batting_stats(html: str) -> list[dict]`

| 項目 | 内容 |
|------|------|
| 入力 | HTML文字列 |
| 出力 | 打者成績の辞書リスト |
| 例外 | `ParseError`（テーブル要素が見つからない場合） |

**出力辞書キー（打者成績）:**

| キー | 型 | 説明 |
|------|----|------|
| `player_name` | str | 選手名 |
| `at_bats` | int | 打数（AB） |
| `runs` | int | 得点（R） |
| `hits` | int | 安打（H） |
| `rbi` | int | 打点（RBI） |
| `strikeouts` | int | 三振（K） |
| `walks` | int | 四球（BB） |
| `hit_by_pitch` | int | 死球（HBP） |
| `sacrifice` | int | 犠打（SAC） |
| `stolen_bases` | int | 盗塁（SB） |
| `errors` | int | 失策（E） |
| `home_runs` | int | 本塁打（HR） |
| `at_bat_results` | str | 全打席結果（カンマ区切り） |

#### `parse_pitching_stats(html: str) -> list[dict]`

| 項目 | 内容 |
|------|------|
| 入力 | HTML文字列 |
| 出力 | 投手成績の辞書リスト |
| 例外 | `ParseError`（テーブル要素が見つからない場合） |

**出力辞書キー（投手成績）:**

| キー | 型 | 説明 |
|------|----|------|
| `player_name` | str | 選手名 |
| `innings_pitched` | str | 投球回（IP）例: `"6.2"` |
| `pitches` | int | 投球数（NP） |
| `batters_faced` | int | 打者数（BF） |
| `hits_allowed` | int | 被安打（H） |
| `hr_allowed` | int | 被本塁打（HR） |
| `walks_allowed` | int | 与四球（BB） |
| `hbp_allowed` | int | 与死球（HBP） |
| `balks` | int | ボーク（BK） |
| `runs_allowed` | int | 失点（R） |
| `earned_runs` | int | 自責点（ER） |

---

### 3.4 npb_bp_exporter.py（CSV出力処理）

**役割:** 整形済みデータをCSVファイルに書き出す

#### `export_batting_csv(records: list[dict], game_id: str, output_dir: str) -> str`

| 項目 | 内容 |
|------|------|
| 入力 | 打者成績リスト、試合ID、出力ディレクトリパス |
| 出力 | 書き出したファイルパス文字列 |
| 例外 | `IOError`（書き込み失敗時） |

#### `export_pitching_csv(records: list[dict], game_id: str, output_dir: str) -> str`

| 項目 | 内容 |
|------|------|
| 入力 | 投手成績リスト、試合ID、出力ディレクトリパス |
| 出力 | 書き出したファイルパス文字列 |
| 例外 | `IOError`（書き込み失敗時） |

**CSV仕様:**

| 項目 | 内容 |
|------|------|
| エンコーディング | UTF-8（BOMなし） |
| 区切り文字 | カンマ `,` |
| ヘッダー行 | あり（1行目） |
| クォート | 全打席結果フィールドはダブルクォートで囲む |

**ファイル名規則:**

| 種別 | ファイル名 |
|------|-----------|
| 打者成績 | `{試合ID}_batting_stats.csv` |
| 投手成績 | `{試合ID}_pitching_stats.csv` |

**出力先:** `data/` ディレクトリ（存在しない場合は自動作成）

---

## 4. データ仕様

### 4.1 打者成績 CSV サンプル

```csv
選手名,打数,得点,安打,打点,三振,四球,死球,犠打,盗塁,失策,本塁打,全打席結果
山田哲人,4,1,2,1,1,0,0,0,0,0,1,"三ゴ,左本,右安,三振"
村上宗隆,3,0,1,1,0,1,0,0,0,0,0,"四球,左安,二ゴ,一ゴ"
```

### 4.2 投手成績 CSV サンプル

```csv
選手名,投球回,投球数,打者数,被安打,被本塁打,与四球,与死球,ボーク,失点,自責点
小川泰弘,6.0,89,24,5,1,2,0,0,2,2
清水昇,2.0,28,8,1,0,1,0,0,0,0
```

---

## 5. エラー処理仕様

| エラー種別 | 検出タイミング | 処理 | ログレベル |
|-----------|--------------|------|-----------|
| 引数未指定 | 起動時 | 使用方法を表示して終了(code=1) | ERROR |
| 試合ID形式不正 | 起動時 | エラーメッセージを表示して終了(code=1) | ERROR |
| HTTP 404 | fetch時 | 「試合が見つかりません」を表示して終了(code=2) | ERROR |
| タイムアウト | fetch時 | 最大3回リトライ後に終了(code=2) | WARNING/ERROR |
| HTML解析失敗 | parse時 | 詳細エラーをログ出力して終了(code=2) | ERROR |
| CSV書き込み失敗 | export時 | エラーメッセージを表示して終了(code=3) | ERROR |

---

## 6. ログ仕様

- 出力先: `logs/npb_bp_stats_collector.log`
- フォーマット: `{日時} [{レベル}] {メッセージ}`
- ローテーション: 1ファイル最大 10MB、最大5世代保持

**出力例:**
```
2026-05-14 12:00:00 [INFO] 試合ID 2021038623 の取得を開始します
2026-05-14 12:00:02 [INFO] HTMLの取得に成功しました
2026-05-14 12:00:02 [INFO] 打者成績: 18件 取得
2026-05-14 12:00:02 [INFO] 投手成績: 5件 取得
2026-05-14 12:00:02 [INFO] data/2021038623_batting_stats.csv を出力しました
2026-05-14 12:00:02 [INFO] data/2021038623_pitching_stats.csv を出力しました
```

---

## 7. 実行方法

```bash
# Bash スクリプト経由（推奨）
./npb-bp-stats-collector.sh 2021038623

# Python で直接実行
python src/npb_bp_scraper.py 2021038623
```

---

## 8. 制約・注意事項

- Yahoo! スポーツナビの利用規約に従い、商用利用・過負荷アクセスは行わない
- HTMLセレクタはソースコード内の定数としてまとめ、サイト変更時に一箇所で修正できるようにする
- 個人利用・学習目的の範囲で使用すること
