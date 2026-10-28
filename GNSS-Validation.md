# GNSS との比較（GNSS validation）

**ひとことで:** 地上の GNSS 局（GPS など衛星測位の観測点）が測った動きと、InSAR の結果を比べて、InSAR の確からしさを確かめること。

GNSS 局は 1 点の 3 次元の動き（東・北・上）を連続して測る。InSAR とは独立した測り方なので、答え合わせに使える。

## 流れ

```mermaid
flowchart LR
    G["GNSS 局の動き<br/>東・北・上"]
    L["衛星の視線方向に直す<br/>入射角・方位角を使う<br/>（enu2los）"]
    R["同じ局を基準にそろえる"]
    C["InSAR の速度と比べる<br/>→ RMSE"]

    G --> L
    L --> R
    R --> C
```

- InSAR は**衛星の[視線方向（LOS）](Line-Of-Sight)の動きしか測れない**ので、GNSS の 3 次元の動きを視線方向に投影してから比べる
- InSAR は相対値（→ [基準点と基準日](Reference-Point)）なので、GNSS も同じ局を基準にした差にそろえる
- 比べた結果のずれを RMSE（二乗平均平方根誤差）で表す。小さいほど一致している

## MintPy では

| やること | 書き方 |
|---|---|
| 地図に GNSS 局を重ねる | `view.py velocity.h5 velocity --show-gnss --ref-gnss <局名> --gnss-comp enu2los` |
| 散布図と RMSE | `mintpy.utils.plot.plot_insar_vs_gnss_scatter()` |

GNSS のデータは UNR（ネバダ大学リノ校）の公開データを自動で取得する（作業ディレクトリに `GNSS-UNR/` ができる）。

## チュートリアルでの実例（ARIA 版）

- 基準の局: P225。3 局（LRA4・ORE2・OREO）は除外
- **RMSE 0.17 cm/年**（1.7 mm/年）
- 出力: `gnss_enu2los_UNR.csv`（局ごとの視線方向の変位・速度）、`insar_vs_gnss_scatter.pdf`
- **補正の良し悪しの判定にも使える。** [対流圏遅延と補正](Tropospheric-Delay)の `height_correlation` を入れると RMSE が 0.17 → 0.25 cm/年に悪化し、補正が本物の動きまで消していたことが分かった（2026-10-28）

## 関連

- [基準点と基準日](Reference-Point) / [時間関数](Time-Function) / [対流圏遅延と補正](Tropospheric-Delay) / [視線方向（LOS）](Line-Of-Sight)
