# scipy の griddata（散らばった点からの補間）

**ひとことで:** 位置がばらばらの点（散布点）に値が付いているとき、それを**等間隔の格子の上の値**に直す関数。
`scipy.interpolate.griddata`。

## 流れ

```mermaid
flowchart LR
    P["散らばった点<br/>位置 points と値 values"]
    G["値を知りたい格子<br/>xi"]
    M["補間の方法<br/>nearest / linear / cubic"]
    O["格子の上の値"]

    P --> O
    G --> O
    M --> O
```

```python
from scipy.interpolate import griddata

grid_val = griddata(points, values, (grid_x, grid_y), method='nearest')
```

| 方法 | やり方 | 点の範囲の外 |
|---|---|---|
| `nearest` | いちばん近い点の値 | 必ずどこかの値が入る |
| `linear` | 点を三角形でつなぎ、その中で直線的に混ぜる | `fill_value`（既定 NaN） |
| `cubic` | なめらかな曲面で補間 | `fill_value`（既定 NaN） |

点が**等間隔の格子に並んでいる**場合は、より速い `RegularGridInterpolator` を使う
（MintPy の[ジオコーディング](Geocoding)の `--software scipy` はこちら）。

## 気をつけること: 点が 0 個のとき

| scipy の版 | `method='nearest'` に点を 0 個渡すと |
|---|---|
| 2022 年当時の版（upstream #850 の traceback） | `IndexError: index 0 is out of bounds for axis 0 with size 0` で**落ちる** |
| 1.18.1（手元で確認） | 落ちずに**全部 NaN** を返す |

どの版で変わったかは調べていない。

## このプロジェクトでの実例（upstream #850）

`lookup_geo2radar.py` は、地理座標で持つ[ルックアップテーブル](Lookup-Table)の各画素を
「レーダー画像上の位置（`rangeCoord`, `azimuthCoord`）に、緯度・経度の値が付いた散布点」とみなし、
griddata でレーダー座標の格子に並べ直している（格子を 10 × 10 の小区画に分けて計算）。

[切り出し（subset）](Subset)の開始位置を引き忘れているため、点の位置がずれ、
**点が 1 つも入らない小区画**ができる（WellsEnvD2T399 で 100 区画中 16 区画）。
古い scipy ではそこで落ち、今の scipy では NaN の穴とずれた結果が出る。

## 関連

- [ルックアップテーブル](Lookup-Table) / [ジオコーディング](Geocoding) / [切り出し（subset）](Subset)
- 公式: https://docs.scipy.org/doc/scipy/reference/generated/scipy.interpolate.griddata.html
