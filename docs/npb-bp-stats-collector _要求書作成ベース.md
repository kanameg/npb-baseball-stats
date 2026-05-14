# npb-stats-collector 要求書作成ベース

## 概要
YahooのSportsnaviページをスクレイピングして、NPBの選手の成績を収集するプログラムです。

## プログラム名
npb-bp-stats-collector

## 使用言語
- Python
- Bash

## 取得情報
参考として以下のページから、以下の成績情報を取得します。
https://baseball.yahoo.co.jp/npb/game/2021038623/stats


- 打者成績
    - 選手名
    - 打数
    - 得点
    - 安打
    - 打点
    - 三振
    - 四球
    - 死球
    - 犠打
    - 盗塁
    - 失策
    - 本塁打
    - 全打席の結果

- 投手成績
    - 選手名
    - 投球回
    - 投球数
    - 打者数
    - 被安打
    - 被本塁打
    - 与四球
    - 与死球
    - ボーク
    - 失点
    - 自責点

## 出力形式
- CSVファイル
    - 打者成績: `2021038623_batting_stats.csv`
    - 投手成績: `2021038623_pitching_stats.csv`
