# HDF5（`.h5` ファイル）

**ひとことで:** 大きな数値の配列と、その説明（メタデータ）を 1 つのファイルにまとめて入れるための形式。
MintPy の入出力（`ifgramStack.h5`、`timeseries.h5`、`velocity.h5` など）はほぼすべて HDF5。

## 中身は 2 種類

```mermaid
flowchart TD
    F["HDF5 ファイル<br/>例: inputs/ifgramStack.h5"]
    D["dataset（データセット）<br/>名前のついた配列<br/>unwrapPhase / coherence / date …"]
    A["attribute（属性）<br/>キーと値の組<br/>WIDTH / LENGTH / SUBSET_XMIN …"]

    F --- D
    F --- A
```

| 種類 | 中身 | 例 |
|---|---|---|
| dataset | 名前のついた多次元の配列 | `ifgramStack.h5` の `unwrapPhase`（干渉画像の枚数 × 行 × 列）、`geometryGeo.h5` の `rangeCoord` |
| attribute | 文字列や数値の「キー = 値」 | 画像の大きさ `LENGTH` / `WIDTH`、座標 `Y_FIRST` / `X_FIRST`、[切り出し（subset）](Subset)の記録 `SUBSET_XMIN` など |

MintPy は属性を**文字列で**書き込む（`src/mintpy/utils/writefile.py` で `str(value)`）。読むときは `int(atr['WIDTH'])` のように変換して使う。

## 中を見る

```bash
info.py inputs/ifgramStack.h5             # dataset と attribute の一覧（MintPy）
info.py inputs/ifgramStack.h5 --compact   # 短く
```

Python から:

```python
import h5py
with h5py.File('inputs/geometryGeo.h5', 'r') as f:
    print(list(f.keys()))            # dataset の名前
    print(dict(f.attrs)['WIDTH'])     # attribute
    rg = f['rangeCoord'][:]           # dataset を numpy 配列として読む

from mintpy.utils import readfile     # MintPy の読み込み関数
data, atr = readfile.read('inputs/geometryGeo.h5', datasetName='rangeCoord')
```

## このプロジェクトでの実例

upstream #850 の調査では、`geometryGeo.h5` と `geometryRadar.h5` の属性 `SUBSET_XMIN` / `SUBSET_YMIN` を比べて、
2 つのファイルが別々の格子で切り出されていることを確かめた（[切り出し（subset）](Subset)）。

## 関連

- [切り出し（subset）](Subset) / [ルックアップテーブル](Lookup-Table)
