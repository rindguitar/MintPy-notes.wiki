# ジオコーディング（geocoding）

**ひとことで:** [レーダー座標](Radar-Coordinates)のデータを、地図と同じ緯度経度の格子に並べ直すこと。
逆向き（地理座標 → レーダー座標）は **radar-coding**（レーダーコーディング）と呼ぶ。

## 流れ

```mermaid
flowchart LR
    A["レーダー座標のデータ<br/>velocity.h5 など"]
    L["ルックアップテーブル<br/>geometryRadar.h5 /<br/>geometryGeo.h5"]
    R["並べ直し<br/>（リサンプリング）<br/>最近傍 or 線形補間"]
    B["地理座標のデータ<br/>geo/geo_velocity.h5"]

    A --> R
    L --> R
    R --> B
```

1. [ルックアップテーブル](Lookup-Table)で、出力する緯度経度の格子の各画素が、レーダー画像のどこにあたるかを求める
2. その位置の値をレーダー画像から取ってくる。位置はふつう画素の真ん中に来ないので、**どう値を決めるか（補間の方法）**を選ぶ

| 補間の方法 | やり方 | 向いているもの |
|---|---|---|
| 最近傍（nearest） | いちばん近い画素の値をそのまま使う | 既定。マスクや整数の分類など、値を混ぜてはいけないもの |
| 線形（linear） | 周りの画素の値を距離に応じて混ぜる | 連続的に変わる量（変位速度など）をなめらかに |

## MintPy では

`geocode.py`（中身は `src/mintpy/objects/resample.py`）。`smallbaselineApp.py` の `geocode` ステップでも呼ばれる。

```bash
geocode.py velocity.h5                       # ルックアップテーブルを自動で探す
geocode.py velocity.h5 -l inputs/geometryRadar.h5 --lalo-step 0.0005 0.0005
geocode.py geo_velocity.h5 --geo2radar       # 逆向き（radar-coding）
```

- `-i / --interp`: `nearest`（既定）か `linear`
- `--software`: 計算に使うライブラリ。`pyresample`（既定）か `scipy`

## 気をつけること

- **線形補間はレーダー座標で持つルックアップテーブル（ISCE など）では動かない。** `-i linear` を指定すると必ずエラーになる（upstream #215、notes #4 で再現）
- [切り出し（subset）](Subset)したデータでは、地理座標で持つルックアップテーブルの値をずらしてから使う必要がある。`resample.py` はこれを正しく行っている

## 関連

- [レーダー座標と地理座標](Radar-Coordinates) / [ルックアップテーブル](Lookup-Table) / [切り出し（subset）](Subset) / [scipy の griddata](Scipy-Griddata)
