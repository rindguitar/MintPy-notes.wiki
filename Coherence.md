# コヒーレンス（coherence）

**ひとことで:** 干渉画像の位相が**どれだけ信頼できるか**を表す 0〜1 の値。1 に近いほど信頼できる。

InSAR は、同じ場所を 2 回撮った画像の位相の差（干渉画像）から地表の変位を測る。
2 回の撮影の間に地表の様子が変わる（植物が育つ、雪が積もる、日数が空く）と、位相がばらばらになり測れなくなる。
この「ばらばら具合」を数値にしたのがコヒーレンス。

## MintPy に出てくる 2 種類

| 種類 | 何について | どこにある | 使いみち |
|---|---|---|---|
| 空間コヒーレンス（spatial coherence） | **干渉画像 1 枚ごと**、画素ごと。周りの画素との揃い具合から推定する | `inputs/ifgramStack.h5` の `coherence` | 品質の悪い画素を時系列の計算から除く。ただし既定では使わない（`mintpy.networkInversion.maskDataset = coherence` にしたときだけ。しきい値 `maskThreshold` の既定は 0.4） |
| 時間コヒーレンス（temporal coherence） | **画素ごと**に 1 つ。時系列に解いた結果と、元の干渉画像の組がどれだけ矛盾しないか | `temporalCoherence.h5` | 信頼できる画素を選ぶマスク（`maskTempCoh.h5`。しきい値 `mintpy.networkInversion.minTempCoh`、既定 0.7） |

## コヒーレンス行列

1 画素について、「どの 2 回の撮影の組（干渉ペア）でコヒーレンスがいくつか」を、縦横を撮影日にした行列で表したもの。
対角線の近く（日付の近い組）ほど値が高く、離れるほど下がるのが普通。

```bash
plot_coherence_matrix.py inputs/ifgramStack.h5 --yx 216 310
```

- 回転させて対角線を横向きにした表示（Yunjun et al. 2019, Fig. 15c）を追加する要望が upstream #1405（notes #8 で保留中）
- このスクリプトには、描き直すたびにカラーバーが増える不具合と、`--save` / `--figsize` が効かない不具合がある（notes #6 / #7）

## 関連

- [マルチルック](Multilook)（空間コヒーレンスの推定には周りの画素を使う） / [レーダー座標と地理座標](Radar-Coordinates) / [ネットワークの逆解析](Network-Inversion)（時間コヒーレンスはここで出る） / [干渉画像](Interferogram)
