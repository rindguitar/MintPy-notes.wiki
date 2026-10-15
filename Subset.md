# 切り出し（subset）

**ひとことで:** 大きな画像から、関心のある範囲だけを四角く切り取ること。
データ量と計算時間を減らすために、InSAR の時系列解析ではよく使う。

## MintPy での指定

範囲は、**画素の番号**か**緯度経度**で指定する。

| 指定方法 | テンプレートのキー | `subset.py` のオプション | 書き方 |
|---|---|---|---|
| 画素の番号（行・列） | `mintpy.subset.yx` | `-y` / `-x` | `y0:y1,x0:x1` |
| 緯度経度 | `mintpy.subset.lalo` | `-l` / `-L`（`--lat` / `--lon`） | `S:N,W:E` |

```bash
subset.py inputs/ifgramStack.h5 -y 400 1500 -x 200 600
subset.py geo_velocity.h5 -l 30.5 30.8 -L 130.3 130.9
```

`smallbaselineApp.py` では、テンプレートに `mintpy.subset.*` を書くと、最初の `load_data` で読み込みながら切り出す。

## 切り出した記録が属性に残る

切り出したファイルの属性（→ [HDF5](HDF5)）には、**元の画像のどこを切り出したか**が残る。

| 属性 | 意味 |
|---|---|
| `SUBSET_XMIN` / `SUBSET_XMAX` | 切り出した範囲の列（元の画像の画素番号） |
| `SUBSET_YMIN` / `SUBSET_YMAX` | 切り出した範囲の行（元の画像の画素番号） |
| `LENGTH` / `WIDTH` | 切り出した**後**の大きさ |

## 落とし穴: 「元の画像の番号」を持っている値

ファイルの中に**別の画像の画素番号**が入っている場合（地理座標で持つ[ルックアップテーブル](Lookup-Table)の
`rangeCoord` / `azimuthCoord` など）、切り出してもその**値**は書き換わらない。
使う側が、相手の画像の切り出し開始位置を引く必要がある。

```mermaid
flowchart TD
    A["元のレーダー画像<br/>779 × 646<br/>（マルチルック後）"]
    B["切り出したレーダー画像<br/>257 × 254<br/>SUBSET_XMIN = 89<br/>SUBSET_YMIN = 11"]
    C["ルックアップテーブルの値<br/>rangeCoord / azimuthCoord<br/>= 元の画像の番号"]
    D["切り出した画像での位置<br/>= 値 − 開始位置<br/>（SUBSET_XMIN / YMIN）"]

    A -->|"切り出し"| B
    C -->|"開始位置を引く"| D
    B -.->|"開始位置を<br/>属性から読む"| D
```

引き忘れると、結果が切り出しの開始位置の分だけ**黙ってずれる**。
upstream #850 の `lookup_geo2radar.py` がこの状態だった（上の数字は WellsEnvD2T399 の実例。notes #5）。
本体の[ジオコーディング](Geocoding)（`src/mintpy/objects/resample.py`）は次のように正しく引いている:

```python
if 'SUBSET_XMIN' in self.src_meta.keys():
    dest_y[dest_y != 0.] -= float(self.src_meta['SUBSET_YMIN'])
    dest_x[dest_x != 0.] -= float(self.src_meta['SUBSET_XMIN'])
```

## 関連

- [ルックアップテーブル](Lookup-Table) / [ジオコーディング](Geocoding) / [マルチルック](Multilook) / [レーダー座標と地理座標](Radar-Coordinates) / [HDF5](HDF5)
