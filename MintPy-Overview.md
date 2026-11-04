# MintPy とは

**ひとことで:** 衛星レーダーの[干渉画像](Interferogram)をたくさん束ねて、地面が「いつ、どれだけ」動いたかを mm の精度で求める時系列解析ソフト。
名前は Miami INsar Time-series software in PYthon の略。火山、地震、地盤沈下、地すべりなどの研究に使われている。

## 全体の中での位置

```mermaid
flowchart TD
    A["衛星のレーダー画像"]
    B["干渉画像を作るソフト<br/>ISCE / ARIA / GAMMA /<br/>GMTSAR / HyP3 /<br/>SNAP など"]
    C["干渉画像の束<br/>（2 つの撮影日の<br/>ペアがたくさん）"]
    D["MintPy<br/>（ここを担当）"]
    E["撮影日ごとの変位の時系列<br/>平均速度の地図"]
    F["確認と解釈<br/>Google Earth・QGIS・GNSS との比較"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
```

MintPy は衛星の生データから干渉画像を作るわけではない。**他のソフトが作った干渉画像を受け取った後の処理**を担当する。

## なぜ必要か

干渉画像 1 枚には、地面の動きのほかに[大気の遅れ](Tropospheric-Delay)、[標高データの誤差](DEM-Error)、[位相アンラップの誤り](Phase-Unwrapping-Error)などが混ざっていて、それだけでは信用できない。
そこで、たくさんのペアを同時に解いて矛盾をなくし、誤差を減らす（→ [ネットワークの逆解析](Network-Inversion)）。

公式チュートリアル（ARIA 版、サンフランシスコ湾）では、961 枚の干渉画像から 189 回分の時系列を解き、[GNSS とのずれ](GNSS-Validation)は約 1.7 mm/年だった。

## 処理の 4 段階

`smallbaselineApp.py` が順に実行する。

| 段階 | やること | 主な出力 |
|---|---|---|
| 1. 読み込みと準備 | 各ソフトの出力を共通の形式（[HDF5](HDF5)）にそろえ、品質の悪い場所を除く目印を作る | `inputs/ifgramStack.h5`、マスク |
| 2. 時系列にする | [基準点](Reference-Point)を決め、ペアの差から撮影日ごとの変位を解く | `timeseries.h5`、`temporalCoherence.h5` |
| 3. 誤差を減らす | 位相アンラップの誤り、DEM 誤差、大気などを見つけて補正する | `timeseries_demErr.h5` など |
| 4. 結果を出す | 速度を求め、地図や外部ツール用に書き出す | `velocity.h5`、KMZ |

## リポジトリの中身

| 種類 | 例 | 役割 |
|---|---|---|
| 全体の司令塔 | `smallbaselineApp.py` | 各ステップを順に動かす |
| 各ステップの単体スクリプト | `dem_error.py`、`timeseries2velocity.py`、`tropo_phase_elevation.py` | ステップを 1 つずつ実行する |
| 読み込み | `prep_*.py`、`load_data.py` | 各ソフトの出力の違いを吸収する |
| 表示 | `view.py`、`tsview.py`、`plot_*.py` | 結果を見る |
| 書き出し | `save_*.py` | KMZ、GeoTIFF などに変換する |
| 変換などの小さな道具 | `lookup_geo2radar.py`（upstream #850） | GAMMA 形式の[ルックアップテーブル](Lookup-Table)を ISCE の形に直す |

## 結果を読むときの注意

- 値は[基準点](Reference-Point)に対する**相対値**
- 値は[衛星の視線方向](Line-Of-Sight)の **1 成分**。上下と水平の動きが混ざっている（チュートリアルの「西が負」は沈下ではなく、主に水平の動きだった）
- 補正は前提つきの計算なので、結果をそのまま信じず、[GNSS](GNSS-Validation) のような**独立した観測で確かめる**
- 「なぜ動いているか」の解釈は、ソフトではなく人の仕事

## 関連

- 公式ドキュメント: https://mintpy.readthedocs.io/
- 論文: Yunjun, Fattahi & Amelung (2019), Computers & Geosciences 133, 104331
