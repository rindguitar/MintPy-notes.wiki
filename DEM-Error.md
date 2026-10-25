# DEM 誤差（DEM error / topographic residual）

**ひとことで:** [干渉画像](Interferogram)を作るときに地形の分の位相を引くが、そのとき使った標高データ（DEM）の誤差の分が位相に残ったもの。
残る量はペアごとの**垂直基線**（2 回の撮影での衛星の位置のずれ）に比例するので、時系列に「ペアによって違うノイズ」として混ざる。

## 仕組み

- 位相には地形（標高）による成分があり、DEM を使って計算して引いている
- DEM の標高が実際と Δz ずれていると、その分の位相が残る。残る量は、そのペアの垂直基線（`bperp`）× Δz に比例する
- 垂直基線はペアごとにばらばらなので、時系列では日付ごとに不規則に上下するノイズに見える

## MintPy での推定

画素ごとに、時系列を「変位のモデル（時間の多項式。地震などの段差も入れられる）＋ 垂直基線 × Δz」で当てはめ、Δz を推定して引く
（Fattahi & Amelung 2013, IEEE TGRS）。

| 項目 | 内容 |
|---|---|
| ステップ | `smallbaselineApp.py --dostep correct_topography`（`dem_error.py`） |
| 設定 | `mintpy.topographicResidual`（既定 `yes`）、`.polyOrder`（変位のモデルの多項式の次数、既定 2）、`.stepDate`（段差の日付） |
| 出力 | `demErr.h5`（推定した Δz、単位 m）、`timeseries_demErr.h5`（取り除いた後の時系列） |

## チュートリアルでの実例（ARIA 版）

- 最初は設定で `mintpy.topographicResidual = no` にしておき、3.2.7 節で `yes` にして実行する流れ
- 推定した DEM 誤差: 中央値 −0.2 m、5〜95 % が −12.9〜7.7 m

## 関連

- [干渉画像](Interferogram)（垂直基線） / [ネットワークの逆解析](Network-Inversion) / [時間関数](Time-Function)
