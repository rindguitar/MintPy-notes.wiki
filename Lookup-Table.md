# ルックアップテーブル（lookup table）

**ひとことで:** [レーダー座標と地理座標](Radar-Coordinates)の**画素どうしの対応表**。
「この画素は、もう一方の格子のどこにあたるか」を画素ごとに記録した配列。

## 2 つの形

処理ソフトによって、対応表を**どちらの格子の上に**作るかが違う。

```mermaid
flowchart LR
    R1["レーダー座標で持つ<br/>（ISCE など）<br/>geometryRadar.h5<br/>latitude / longitude"]
    G1["地理座標で持つ<br/>（GAMMA・ROI_PAC）<br/>geometryGeo.h5<br/>rangeCoord / azimuthCoord"]
    OUT["地理座標の成果物<br/>geo_*.h5"]
    R1 -->|"ジオコーディング"| OUT
    G1 -->|"ジオコーディング"| OUT
```

| 形 | 格子 | 中身（画素ごと） | 主な処理ソフト |
|---|---|---|---|
| レーダー座標で持つ | レーダー座標 | その画素の**緯度・経度**（`latitude` / `longitude`） | ISCE |
| 地理座標で持つ | 地理座標 | その画素が写っている**レーダー画像の位置**（`rangeCoord` = 列、`azimuthCoord` = 行） | GAMMA、ROI_PAC |

どちらも同じ情報を逆向きに持っているだけで、[ジオコーディング](Geocoding)にはどちらも使える。

## 気をつけること: 値は「どの格子の座標」か

地理座標で持つ形の `rangeCoord` / `azimuthCoord` は、**レーダー画像の画素番号**。
ここで「どのレーダー画像の」が問題になる。

- **[切り出し（subset）](Subset)をしても、値は切り出す前のレーダー画像の番号のまま。**
  使う側が切り出しの開始位置（`SUBSET_XMIN` / `SUBSET_YMIN`）を引く必要がある
- **[マルチルック](Multilook)をすると、値は縮小後の番号に直される**（`load_data` で `xstep` / `ystep` で割る。
  `src/mintpy/objects/stackDict.py`）

## このプロジェクトでの実例（upstream #850）

`lookup_geo2radar.py` は、地理座標で持つ対応表から、レーダー座標の `latitude` / `longitude` を作るツール
（散らばった点からの補間に [scipy の griddata](Scipy-Griddata) を使う）。

このツールは切り出しの開始位置を引いていないため、切り出したデータでは緯度経度が
**レンジ方向 89 画素・アジマス方向 11 画素ずれて書き込まれる**（WellsEnvD2T399 で確認）。
本体のジオコーディング（`resample.py`）は正しく引いている。詳細は notes リポジトリの `logs/2026-10-13-issue-850-repro.md`。

## 関連

- [レーダー座標と地理座標](Radar-Coordinates) / [ジオコーディング](Geocoding) / [切り出し（subset）](Subset) / [マルチルック](Multilook) / [scipy の griddata](Scipy-Griddata) / [HDF5](HDF5)
