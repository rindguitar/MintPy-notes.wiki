# ネットワークの逆解析（network inversion）

**ひとことで:** たくさんの[干渉画像](Interferogram)（2 つの日付の差）から、**撮影日ごとの変位（時系列）**を逆算すること。
画素ごとに連立方程式を最小二乗で解く。

## 流れ

```mermaid
flowchart LR
    A["干渉画像<br/>（ペアごとの差）<br/>例: 961 枚"]
    B["画素ごとに<br/>連立方程式を<br/>最小二乗で解く"]
    T["撮影日ごとの変位<br/>（時系列）<br/>例: 189 日分"]
    Q["時間コヒーレンス<br/>（解いた結果と<br/>元の差の矛盾のなさ）"]

    A --> B
    B --> T
    B --> Q
```

- 1 枚の干渉画像は「日付 2 の変位 − 日付 1 の変位」を表す。ペアがたくさんあれば、各日付の変位を未知数とする連立方程式になる
- 最初の日を 0 とすると、未知数は「撮影日の数 − 1」個。チュートリアルでは**式が 961 本、未知数が 188 個**で、式のほうがずっと多い（冗長）
- 冗長なので、解いた結果で元の差をどれだけ再現できるかが分かる。それが**時間コヒーレンス**（1 に近いほど矛盾がない。→ [コヒーレンス](Coherence)）
- 日付の近いペア（small baseline）を中心に組むのは、間隔が短いほど[コヒーレンス](Coherence)が高く位相が信頼できるから。この手法を SBAS（small baseline subset）と呼ぶ

## MintPy では

| 項目 | 内容 |
|---|---|
| ステップ | `smallbaselineApp.py --dostep invert_network`（`ifgram_inversion.py`） |
| 入力 | `inputs/ifgramStack.h5` の `unwrapPhase`（[位相アンラップの誤り](Phase-Unwrapping-Error)を直した後は `unwrapPhase_bridging` など） |
| 出力 | `timeseries.h5`（時系列）、`temporalCoherence.h5`、`numInvIfgram.h5`（画素ごとに使ったペアの数） |
| 重み | `mintpy.networkInversion.weightFunc`（`var` / `fim` / `coh` / `no`、既定 `var`）。チュートリアルは `no`（重みなし） |
| 画素ごとの除外 | `mintpy.networkInversion.maskDataset`（コヒーレンスの低いペアを画素ごとに除くなど。既定は使わない） |

画像が大きいときは、メモリに収まるように区画に分けて計算する（チュートリアルでは 4 区画）。

## チュートリアルでの実例（ARIA 版）

- 961 枚 × 1021 × 1021 画素。解いた画素は 72.5 %（水域やデータの無い画素を除く）
- [位相アンラップの誤り](Phase-Unwrapping-Error)を直してから解き直すと、時間コヒーレンスの中央値が 0.826 → 0.853 に上がった

## 関連

- [干渉画像](Interferogram) / [基準点と基準日](Reference-Point) / [位相アンラップの誤り](Phase-Unwrapping-Error) / [コヒーレンス](Coherence) / [時間関数](Time-Function)
