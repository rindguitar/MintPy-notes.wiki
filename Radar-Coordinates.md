# レーダー座標と地理座標（radar / geo coordinates）

**ひとことで:** 衛星が撮ったままの画像の格子（レーダー座標）と、地図の緯度経度の格子（地理座標）。
InSAR のデータは、どちらの格子で並んでいるかで扱い方が変わる。

## 2 つの座標

| | レーダー座標 | 地理座標 |
|---|---|---|
| 軸 | **range**（レンジ: 衛星から地面への視線方向の距離）と **azimuth**（アジマス: 衛星の飛行方向） | 緯度・経度（または UTM の東距・北距） |
| 画素の並び | 撮影の順番どおり。地図に重ねると斜めにゆがむ | 地図と同じ向きの等間隔の格子 |
| 呼び方 | radar-coded、radar coordinates、`*.rdr` | geocoded、geo coordinates、`geo_*.h5` |
| 処理の段階 | 干渉画像を作る・時系列を解くなど、計算の大半 | 最後に地図として見る・他のデータと重ねる |

レーダー座標の画素は、地面の上では斜めの平行四辺形のような形に並ぶ。
そのため、レーダー座標の画像をそのまま地図に重ねることはできず、**ルックアップテーブル**で対応を取って変換する
（→ [ジオコーディング](Geocoding)）。

## MintPy でどちらか見分ける

ファイルの属性（attribute、→ [HDF5](HDF5)）に `Y_FIRST` / `X_FIRST` があれば地理座標、無ければレーダー座標。

| 属性 | 意味 |
|---|---|
| `Y_FIRST`, `X_FIRST` | 左上の画素の角の緯度・経度（UTM の場合は北距・東距） |
| `Y_STEP`, `X_STEP` | 1 画素の大きさ（度、または m）。`Y_STEP` は普通マイナス（北から南へ並ぶため） |
| `LENGTH`, `WIDTH` | 画像の行数・列数（どちらの座標でもある） |

```bash
info.py velocity.h5 --compact        # 属性を一覧する
```

本体のコードでも、`'Y_FIRST' in metadata` で地理座標かどうかを判定している箇所が多い
（例: `src/mintpy/objects/resample.py`）。

## このプロジェクトでの実例

- FernandinaSenDT128（ISCE2）: 計算は `inputs/ifgramStack.h5` などレーダー座標で行い、最後に `geo/geo_velocity.h5` を作る
- WellsEnvD2T399（GAMMA）: レーダー座標のスタック（257 × 254）と、地理座標のルックアップテーブル `geometryGeo.h5`（763 × 544）が並存する

## 関連

- [ルックアップテーブル](Lookup-Table) / [ジオコーディング](Geocoding) / [切り出し（subset）](Subset) / [マルチルック](Multilook)
