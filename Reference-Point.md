# 基準点と基準日（reference point / reference date）

**ひとことで:** InSAR の値は**相対的**なので、「どこ（基準点）」と「いつ（基準日）」を基準にした差なのかを決める必要がある。

[干渉画像](Interferogram)の位相には、画像全体に共通する定数のずれが残っていて、絶対的な値には意味がない。
そこで、ある 1 点を「動かない」とみなして全部の値をその点との差にし（空間の基準）、
ある 1 日を「ゼロ」として時系列を表す（時間の基準）。

## 基準点（空間の基準）

| 項目 | 内容 |
|---|---|
| ステップ | `smallbaselineApp.py --dostep reference_point`（`reference_point.py`） |
| 指定 | `mintpy.reference.lalo`（緯度経度）または `mintpy.reference.yx`（画素の番号） |
| 自動（`auto`） | 平均空間コヒーレンス（`avgSpatialCoh.h5`）が高い画素（既定 0.85 以上）から選ぶ |
| 結果 | ファイルの属性 `REF_Y` / `REF_X` / `REF_LAT` / `REF_LON` |

選び方の目安:

- **本当に動いていない場所**を選ぶ（動いている場所を選ぶと、その動きが全体に逆向きに乗る）
- [コヒーレンス](Coherence)が高く、位相が安定している場所
- 解析したい地域から遠すぎない場所（遠いと大気の違いなどが乗りやすい）
- GNSS 局があれば、その場所にすると [GNSS との比較](GNSS-Validation)がしやすい

## 基準日（時間の基準）

| 項目 | 内容 |
|---|---|
| ステップ | `--dostep reference_date` |
| 指定 | `mintpy.reference.date`（日付） |
| 自動（`auto`） | `reference_date.txt` の日 = 時系列の残差（ノイズ）が一番小さい撮影日（前の `residual_RMS` ステップで決まる） |

## チュートリアルでの実例（ARIA 版、サンフランシスコ湾）

- 基準点: 設定で `mintpy.reference.lalo = 37.69, -122.07` → 画素 (493, 637)
- 基準日: 2021-03-17（残差が最小の日）
- 公式の課題（`workflows/README.md`）には「基準点を自分で選び直し、その理由を説明する」がある

## 関連

- [ネットワークの逆解析](Network-Inversion) / [コヒーレンス](Coherence) / [GNSS との比較](GNSS-Validation) / [干渉画像](Interferogram)
