# ドキュメントマップ

全ページ間のリンク関係（Home とこのページを除く）。線は「どちらかがもう一方にリンクしている」ことを表す。
まとまり（ブロック）は、リンクの密なところを機械的に検出して決めた（貪欲モジュラリティ最大化）。名前だけ中身を見て付けた。
**ページを追加したりリンクを張り替えたら、この図も作り直す。**

最終更新: 2026-10-15（13 ページ / 19 本）

## 全体図

```mermaid
flowchart LR
    B1["ブロック 1<br/>座標の対応と変換<br/>5 ページ"]
    B2["ブロック 2<br/>画像と画素の基礎<br/>3 ページ"]
    B3["ブロック 3<br/>インストールとバージョン<br/>2 ページ"]
    B4["ブロック 4<br/>進捗バー<br/>2 ページ"]
    B5["ブロック 5<br/>コミット前の自動チェック<br/>1 ページ（孤立）"]

    B1 ---|"6 本"| B2
```

ブロック 3・4・5 は、他のブロックとリンクでつながっていない。

**Home の分類とのずれ:** [HDF5](HDF5) と [scipy の griddata](Scipy-Griddata) は Home では「ライブラリ・ツールの仕組み」に置いているが、
リンクの上ではブロック 1（InSAR の座標の話）に入る。どちらも upstream #850 の調査を通して説明しているため。

## ブロック 1: 座標の対応と変換

この 5 ページは互いにほぼ全部つながっている（10 通りのうち 8 通り）。

- [ルックアップテーブル](Lookup-Table)
- [ジオコーディング](Geocoding)
- [切り出し（subset）](Subset)
- [HDF5](HDF5)
- [scipy の griddata](Scipy-Griddata)

つながっていない組: [ジオコーディング](Geocoding) と [HDF5](HDF5)、[HDF5](HDF5) と [scipy の griddata](Scipy-Griddata)

## ブロック 2: 画像と画素の基礎

この 3 ページは互いに全部つながっている。

- [レーダー座標と地理座標](Radar-Coordinates)
- [マルチルック](Multilook)
- [コヒーレンス](Coherence)

## ブロック 3: インストールとバージョン

[setuptools_scm](Setuptools-SCM) と [editable install](Editable-Install)（互いにリンク）

## ブロック 4: 進捗バー

[tqdm](Tqdm) と [ptime.progressBar](Ptime-ProgressBar)（互いにリンク）

## ブロック 5: 孤立ページ

| ページ | 備考 |
|---|---|
| [pre-commit](Pre-Commit) | 関連する概念ページがまだ無い |

## ブロック間のリンク（ブロック 1 ↔ ブロック 2、6 本）

| ブロック 1 のページ | ブロック 2 のページ |
|---|---|
| [ルックアップテーブル](Lookup-Table) | [レーダー座標と地理座標](Radar-Coordinates) |
| [ルックアップテーブル](Lookup-Table) | [マルチルック](Multilook) |
| [ジオコーディング](Geocoding) | [レーダー座標と地理座標](Radar-Coordinates) |
| [切り出し（subset）](Subset) | [レーダー座標と地理座標](Radar-Coordinates) |
| [切り出し（subset）](Subset) | [マルチルック](Multilook) |
| [HDF5](HDF5) | [レーダー座標と地理座標](Radar-Coordinates) |
