# ドキュメントマップ

全ページ間のリンク関係（Home とこのページを除く）。線は「どちらかがもう一方にリンクしている」ことを表す。
まとまり（ブロック）は、リンクの密なところを機械的に検出して決めた（貪欲モジュラリティ最大化。大きいブロックはもう一段分けた）。名前だけ中身を見て付けた。
**ページを追加したりリンクを張り替えたら、この図も作り直す。**

最終更新: 2026-10-28（22 ページ / 43 本）

## 全体図

```mermaid
flowchart LR
    B12["1-2<br/>補正と検証<br/>5 ページ"]
    B11["1-1<br/>位相から時系列へ<br/>5 ページ"]
    B21["2-1<br/>画像と格子<br/>4 ページ"]
    B22["2-2<br/>座標の対応と変換<br/>3 ページ"]
    B3["3<br/>インストールとバージョン<br/>2 ページ"]
    B4["4<br/>進捗バー<br/>2 ページ"]
    B5["5<br/>コミット前の自動チェック<br/>1 ページ（孤立）"]

    B12 ---|"7 本"| B11
    B11 ---|"4 本"| B21
    B21 ---|"7 本"| B22
```

ブロック 3・4・5 は、他のブロックとリンクでつながっていない。
1-1 と 1-2 が時系列解析（公式チュートリアルの流れ）、2-1 と 2-2 が座標とデータ形式（upstream #850 の調査）のまとまり。

**Home の分類とのずれ:**

- [コヒーレンス](Coherence) は Home では「InSAR・MintPy の基礎」だが、リンクの上では時系列解析側（1-1）に入る
- [HDF5](HDF5)（2-1）と [scipy の griddata](Scipy-Griddata)（2-2）は Home では「ライブラリ・ツールの仕組み」だが、リンクの上では座標の話に入る。どちらも upstream #850 の調査を通して説明しているため

## ブロック 1-1: 位相から時系列へ

この 5 ページは互いにほぼ全部つながっている（10 通りのうち 8 通り）。

- [干渉画像](Interferogram)
- [コヒーレンス](Coherence)
- [位相アンラップの誤り](Phase-Unwrapping-Error)
- [閉合位相の偏り](Closure-Phase-Bias)
- [ネットワークの逆解析](Network-Inversion)

つながっていない組: [閉合位相の偏り](Closure-Phase-Bias) と [コヒーレンス](Coherence)、[閉合位相の偏り](Closure-Phase-Bias) と [ネットワークの逆解析](Network-Inversion)

## ブロック 1-2: 補正と検証

```mermaid
flowchart LR
    RP["基準点と基準日<br/>Reference-Point"]
    TD["対流圏遅延と補正<br/>Tropospheric-Delay"]
    DE["DEM 誤差<br/>DEM-Error"]
    TF["時間関数<br/>Time-Function"]
    GV["GNSS との比較<br/>GNSS-Validation"]

    RP --- TD
    TD --- DE
    TD --- TF
    DE --- TF
    TF --- GV
    RP --- GV
    TD --- GV
```

ページ: [基準点と基準日](Reference-Point) / [対流圏遅延と補正](Tropospheric-Delay) / [DEM 誤差](DEM-Error) / [時間関数](Time-Function) / [GNSS との比較](GNSS-Validation)

## ブロック 2-1: 画像と格子

この 4 ページは互いにほぼ全部つながっている（6 通りのうち 5 通り）。

- [レーダー座標と地理座標](Radar-Coordinates)
- [マルチルック](Multilook)
- [切り出し（subset）](Subset)
- [HDF5](HDF5)

つながっていない組: [HDF5](HDF5) と [マルチルック](Multilook)

## ブロック 2-2: 座標の対応と変換

この 3 ページは互いに全部つながっている。

- [ルックアップテーブル](Lookup-Table)
- [ジオコーディング](Geocoding)
- [scipy の griddata](Scipy-Griddata)

## ブロック 3: インストールとバージョン

[setuptools_scm](Setuptools-SCM) と [editable install](Editable-Install)（互いにリンク）

## ブロック 4: 進捗バー

[tqdm](Tqdm) と [ptime.progressBar](Ptime-ProgressBar)（互いにリンク）

## ブロック 5: 孤立ページ

| ページ | 備考 |
|---|---|
| [pre-commit](Pre-Commit) | 関連する概念ページがまだ無い |

## ブロック間のリンク

### 1-1 ↔ 1-2（7 本）

| 1-1 のページ | 1-2 のページ |
|---|---|
| [干渉画像](Interferogram) | [基準点と基準日](Reference-Point) |
| [干渉画像](Interferogram) | [DEM 誤差](DEM-Error) |
| [干渉画像](Interferogram) | [対流圏遅延と補正](Tropospheric-Delay) |
| [コヒーレンス](Coherence) | [基準点と基準日](Reference-Point) |
| [ネットワークの逆解析](Network-Inversion) | [基準点と基準日](Reference-Point) |
| [ネットワークの逆解析](Network-Inversion) | [DEM 誤差](DEM-Error) |
| [ネットワークの逆解析](Network-Inversion) | [時間関数](Time-Function) |

### 1-1 ↔ 2-1（4 本）

| 1-1 のページ | 2-1 のページ |
|---|---|
| [閉合位相の偏り](Closure-Phase-Bias) | [マルチルック](Multilook) |
| [コヒーレンス](Coherence) | [マルチルック](Multilook) |
| [コヒーレンス](Coherence) | [レーダー座標と地理座標](Radar-Coordinates) |
| [干渉画像](Interferogram) | [HDF5](HDF5) |

### 2-1 ↔ 2-2（7 本）

| 2-1 のページ | 2-2 のページ |
|---|---|
| [レーダー座標と地理座標](Radar-Coordinates) | [ジオコーディング](Geocoding) |
| [レーダー座標と地理座標](Radar-Coordinates) | [ルックアップテーブル](Lookup-Table) |
| [切り出し（subset）](Subset) | [ジオコーディング](Geocoding) |
| [切り出し（subset）](Subset) | [ルックアップテーブル](Lookup-Table) |
| [切り出し（subset）](Subset) | [scipy の griddata](Scipy-Griddata) |
| [マルチルック](Multilook) | [ルックアップテーブル](Lookup-Table) |
| [HDF5](HDF5) | [ルックアップテーブル](Lookup-Table) |
