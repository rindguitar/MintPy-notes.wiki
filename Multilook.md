# マルチルック（multilook）

**ひとことで:** 隣り合う画素をまとめて 1 画素にすること。画像は小さく（粗く）なるが、ノイズが減り、計算が軽くなる。

まとめた画素の数を **looks**（ルック数）と呼ぶ。アジマス方向に 2、レンジ方向に 2 まとめれば「2 × 2 looks」。

## 流れ

```mermaid
flowchart LR
    A["元の画像<br/>4 × 4 画素"]
    B["2 × 2 ずつまとめる<br/>平均・中央値・<br/>間引き のどれか"]
    C["マルチルック後<br/>2 × 2 画素"]

    A --> B
    B --> C
```

| まとめ方 | MintPy の指定 | 特徴 |
|---|---|---|
| 間引き | `nearest`（既定） | 速い。代表の 1 画素を取るだけ |
| 平均 | `mean` | ノイズが最も減る |
| 中央値 | `median` | 外れ値に強い |

## MintPy では

- テンプレート: `mintpy.multilook.ystep` / `xstep`（何画素ずつまとめるか）と `mintpy.multilook.method`
- 単体のコマンド: `multilook.py`
- 属性 `ALOOKS` / `RLOOKS` に、アジマス / レンジ方向の**累計のルック数**が残る

## 気をつけること

マルチルックで画素の番号の尺度が変わる。**別の画像の画素番号を値として持つデータ**
（地理座標で持つ[ルックアップテーブル](Lookup-Table)の `rangeCoord` / `azimuthCoord`）は、値も同じ倍率で割る必要がある。
MintPy は `load_data` のときに割っている（`src/mintpy/objects/stackDict.py`。
ログに `scale value of rangeCoord by 1/2 due to multilooking` と出る）。

[切り出し（subset）](Subset)の開始位置とは扱いが違う点に注意（切り出しでは値は書き換わらない）。

## このプロジェクトでの実例

WellsEnvD2T399（GAMMA）のテスト設定は `mintpy.multilook.xstep = 2` / `ystep = 2`。
GAMMA で作った干渉画像の時点でアジマス 20 × レンジ 4 looks なので、`inputs/ifgramStack.h5` の属性は
`ALOOKS = 40`、`RLOOKS = 8` になっている。

## 関連

- [切り出し（subset）](Subset) / [ルックアップテーブル](Lookup-Table) / [レーダー座標と地理座標](Radar-Coordinates) / [コヒーレンス](Coherence)
