# ドキュメントマップ

全ページ間のリンク関係（Home、このページ、入口の [MintPy とは](MintPy-Overview) を除く）。線は「どちらかがもう一方にリンクしている」ことを表す。
まとまり（ブロック）は、リンクの密なところを機械的に検出して決めた（貪欲モジュラリティ最大化。大きいブロックはもう一段分けた）。名前だけ中身を見て付けた。
**ページを追加したりリンクを張り替えたら、この図も作り直す。**

最終更新: 2026-11-04（入口を除く 23 ページ / 47 本）

## 全体図

```mermaid
flowchart LR
    B12["1-2<br/>座標の対応と変換<br/>3 ページ"]
    B11["1-1<br/>画像と格子<br/>4 ページ"]
    B22["2-2<br/>時系列にする<br/>3 ページ"]
    B21["2-1<br/>位相の誤差<br/>3 ページ"]
    B3["3<br/>補正と検証<br/>5 ページ"]
    B4["4<br/>インストールとバージョン<br/>2 ページ"]
    B5["5<br/>進捗バー<br/>2 ページ"]
    B6["6<br/>コミット前の自動チェック<br/>1 ページ（孤立）"]

    B12 ---|"7 本"| B11
    B11 ---|"2 本"| B22
    B11 ---|"2 本"| B21
    B21 ---|"5 本"| B22
    B11 ---|"1 本"| B3
    B22 ---|"4 本"| B3
    B21 ---|"3 本"| B3
```

ブロック 4・5・6 は、他のブロックとリンクでつながっていない。
1-1 と 1-2 は座標とデータ形式（upstream #850 の調査）、2-1・2-2・3 は時系列解析（公式チュートリアルとその振り返り）のまとまり。

**Home の分類とのずれ:**

- [コヒーレンス](Coherence) と [視線方向（LOS）](Line-Of-Sight) は Home では「InSAR・MintPy の基礎」だが、リンクの上ではそれぞれ時系列解析側（2-2、3）に入る
- [HDF5](HDF5)（1-1）と [scipy の griddata](Scipy-Griddata)（1-2）は Home では「ライブラリ・ツールの仕組み」だが、リンクの上では座標の話に入る。どちらも upstream #850 の調査を通して説明しているため

## ブロック 1-1: 画像と格子

この 4 ページは互いにほぼ全部つながっている（6 通りのうち 5 通り）。

- [レーダー座標と地理座標](Radar-Coordinates)
- [マルチルック](Multilook)
- [切り出し（subset）](Subset)
- [HDF5](HDF5)

つながっていない組: [HDF5](HDF5) と [マルチルック](Multilook)

## ブロック 1-2: 座標の対応と変換

この 3 ページは互いに全部つながっている。

- [ルックアップテーブル](Lookup-Table)
- [ジオコーディング](Geocoding)
- [scipy の griddata](Scipy-Griddata)

## ブロック 2-1: 位相の誤差

この 3 ページは互いに全部つながっている。

- [干渉画像](Interferogram)
- [位相アンラップの誤り](Phase-Unwrapping-Error)
- [閉合位相の偏り](Closure-Phase-Bias)

## ブロック 2-2: 時系列にする

この 3 ページは互いに全部つながっている。

- [コヒーレンス](Coherence)
- [ネットワークの逆解析](Network-Inversion)
- [基準点と基準日](Reference-Point)

## ブロック 3: 補正と検証

```mermaid
flowchart LR
    LS["視線方向<br/>Line-Of-Sight"]
    GV["GNSS との比較<br/>GNSS-Validation"]
    TD["対流圏遅延と補正<br/>Tropospheric-Delay"]
    TF["時間関数<br/>Time-Function"]
    DE["DEM 誤差<br/>DEM-Error"]

    TD --- LS
    GV --- LS
    TD --- GV
    TF --- GV
    TD --- TF
    DE --- TD
    DE --- TF
```

ページ: [対流圏遅延と補正](Tropospheric-Delay) / [DEM 誤差](DEM-Error) / [時間関数](Time-Function) / [GNSS との比較](GNSS-Validation) / [視線方向（LOS）](Line-Of-Sight)

## ブロック 4: インストールとバージョン

[setuptools_scm](Setuptools-SCM) と [editable install](Editable-Install)（互いにリンク）

## ブロック 5: 進捗バー

[tqdm](Tqdm) と [ptime.progressBar](Ptime-ProgressBar)（互いにリンク）

## ブロック 6: 孤立ページ

| ページ | 備考 |
|---|---|
| [pre-commit](Pre-Commit) | 関連する概念ページがまだ無い |

## 図から除いた入口のページ

[MintPy とは](MintPy-Overview) は Home と同じく全体の入口で、ブロックをまたいで多くのページへリンクしている。
計算に入れるとブロック間の線が 7 本から 11 本に増えて図が読みにくくなるので、図からは除き、リンク先をここに残す（10 本）。

[干渉画像](Interferogram) / [対流圏遅延と補正](Tropospheric-Delay) / [DEM 誤差](DEM-Error) / [位相アンラップの誤り](Phase-Unwrapping-Error) / [ネットワークの逆解析](Network-Inversion) / [GNSS との比較](GNSS-Validation) / [HDF5](HDF5) / [基準点と基準日](Reference-Point) / [ルックアップテーブル](Lookup-Table) / [視線方向（LOS）](Line-Of-Sight)

**作り直すときは、リンクの抽出スクリプトの除外リストに `MintPy-Overview` も入れる。**

## ブロック間のリンク

### 1-1 ↔ 1-2（7 本）

| 1-1 のページ | 1-2 のページ |
|---|---|
| [レーダー座標と地理座標](Radar-Coordinates) | [ジオコーディング](Geocoding) |
| [レーダー座標と地理座標](Radar-Coordinates) | [ルックアップテーブル](Lookup-Table) |
| [切り出し（subset）](Subset) | [ジオコーディング](Geocoding) |
| [切り出し（subset）](Subset) | [ルックアップテーブル](Lookup-Table) |
| [切り出し（subset）](Subset) | [scipy の griddata](Scipy-Griddata) |
| [マルチルック](Multilook) | [ルックアップテーブル](Lookup-Table) |
| [HDF5](HDF5) | [ルックアップテーブル](Lookup-Table) |

### 1-1 ↔ 2-1（2 本）

| 1-1 のページ | 2-1 のページ |
|---|---|
| [マルチルック](Multilook) | [閉合位相の偏り](Closure-Phase-Bias) |
| [HDF5](HDF5) | [干渉画像](Interferogram) |

### 1-1 ↔ 2-2（2 本）

| 1-1 のページ | 2-2 のページ |
|---|---|
| [マルチルック](Multilook) | [コヒーレンス](Coherence) |
| [レーダー座標と地理座標](Radar-Coordinates) | [コヒーレンス](Coherence) |

### 1-1 ↔ 3（1 本）

| 1-1 のページ | 3 のページ |
|---|---|
| [レーダー座標と地理座標](Radar-Coordinates) | [視線方向（LOS）](Line-Of-Sight) |

### 2-1 ↔ 2-2（5 本）

| 2-1 のページ | 2-2 のページ |
|---|---|
| [干渉画像](Interferogram) | [コヒーレンス](Coherence) |
| [干渉画像](Interferogram) | [ネットワークの逆解析](Network-Inversion) |
| [干渉画像](Interferogram) | [基準点と基準日](Reference-Point) |
| [位相アンラップの誤り](Phase-Unwrapping-Error) | [コヒーレンス](Coherence) |
| [位相アンラップの誤り](Phase-Unwrapping-Error) | [ネットワークの逆解析](Network-Inversion) |

### 2-1 ↔ 3（3 本）

| 2-1 のページ | 3 のページ |
|---|---|
| [干渉画像](Interferogram) | [DEM 誤差](DEM-Error) |
| [干渉画像](Interferogram) | [対流圏遅延と補正](Tropospheric-Delay) |
| [干渉画像](Interferogram) | [視線方向（LOS）](Line-Of-Sight) |

### 2-2 ↔ 3（4 本）

| 2-2 のページ | 3 のページ |
|---|---|
| [ネットワークの逆解析](Network-Inversion) | [DEM 誤差](DEM-Error) |
| [ネットワークの逆解析](Network-Inversion) | [時間関数](Time-Function) |
| [基準点と基準日](Reference-Point) | [GNSS との比較](GNSS-Validation) |
| [基準点と基準日](Reference-Point) | [対流圏遅延と補正](Tropospheric-Delay) |
