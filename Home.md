# MintPy-notes wiki

[MintPy](https://github.com/insarlab/MintPy)（InSAR 時系列解析ツール）にコントリビュートするための用語集・調査メモ。
全ページの繋がりは **[ドキュメントマップ](Documentation-Map)** を参照。

**初めて読むなら:** まず [MintPy とは](MintPy-Overview)（何をするソフトか・全体の流れ）。続けて [レーダー座標と地理座標](Radar-Coordinates) → [ルックアップテーブル](Lookup-Table) → [ジオコーディング](Geocoding)
→ [切り出し（subset）](Subset) / [マルチルック](Multilook) の順に読むと、upstream #850 の話（切り出したデータで緯度経度がずれる）まで追える。
時系列解析の流れは [干渉画像](Interferogram) → [基準点と基準日](Reference-Point) → [ネットワークの逆解析](Network-Inversion) → [位相アンラップの誤り](Phase-Unwrapping-Error) → [DEM 誤差](DEM-Error) → [時間関数](Time-Function) の順（公式チュートリアルの順番）。

## 技術ドキュメント

<details>
<summary><b>InSAR・MintPy の基礎</b> — 衛星画像の座標・品質の考え方。他の InSAR ソフトでも通じる知識</summary>

- **[MintPy とは](MintPy-Overview)** - 何をするソフトか・全体の中での位置・処理の 4 段階・リポジトリの中身・結果を読むときの注意
- **[レーダー座標と地理座標（radar / geo coordinates）](Radar-Coordinates)** - 衛星が撮ったままの格子と地図の格子・MintPy での見分け方
- **[視線方向（LOS: line of sight）](Line-Of-Sight)** - InSAR が測れるのは 1 方向だけ・上下と東西が混ざる・2 方向の軌道や GNSS で分ける
- **[ルックアップテーブル（lookup table）](Lookup-Table)** - 2 つの座標の対応表・ISCE 型と GAMMA 型の違い・値がどの格子の番号か
- **[ジオコーディング（geocoding）](Geocoding)** - レーダー座標から地図の格子への並べ直し・最近傍と線形補間
- **[切り出し（subset）](Subset)** - 範囲の指定方法・`SUBSET_XMIN` などの記録・開始位置を引き忘れるとずれる
- **[マルチルック（multilook）](Multilook)** - 画素をまとめて粗くする・ルック数・座標の尺度が変わる
- **[コヒーレンス（coherence）](Coherence)** - 位相の信頼度・空間コヒーレンスと時間コヒーレンス・コヒーレンス行列

</details>

<details>
<summary><b>時系列解析のステップ</b> — <code>smallbaselineApp.py</code> の処理の流れに出てくる概念。公式チュートリアル（ARIA 版）の順</summary>

- **[干渉画像（interferogram）](Interferogram)** - 2 回の撮影の位相の差・中身（変位・地形・大気・ノイズ）・時間基線と垂直基線
- **[基準点と基準日（reference point / date）](Reference-Point)** - InSAR が相対値である理由・基準点の選び方・基準日の自動選択
- **[ネットワークの逆解析（network inversion）](Network-Inversion)** - たくさんのペアから日付ごとの変位を解く・時間コヒーレンス・SBAS
- **[位相アンラップの誤り（phase unwrapping error）](Phase-Unwrapping-Error)** - 2π の整数倍のずれ・3 枚の組で見つける・bridging などで直す
- **[対流圏遅延と補正（tropospheric delay）](Tropospheric-Delay)** - 大気で電波が遅れる・成層と乱流・ERA5 / height_correlation などの補正方法
- **[閉合位相の偏り（non-closure phase bias）](Closure-Phase-Bias)** - 整数倍でない小さなずれ・アンラップの誤りとの違い・出やすい場所を除く
- **[DEM 誤差（DEM error）](DEM-Error)** - 標高データの誤差が垂直基線に比例して残る・画素ごとに推定して引く
- **[GNSS との比較（GNSS validation）](GNSS-Validation)** - 視線方向に直して同じ局を基準に比べる・RMSE
- **[時間関数（time function）](Time-Function)** - 直線・季節変動・段差などの足し算で時系列を表す

</details>

<details>
<summary><b>ライブラリ・ツールの仕組み</b> — Python のパッケージングや開発ツール、データ形式。MintPy 以外でも通じる知識</summary>

- **[HDF5（`.h5` ファイル）](HDF5)** - dataset と attribute・中身の見方（`info.py`、h5py）
- **[tqdm（進捗バーのライブラリ）](Tqdm)** - ループに進捗バーを付ける・MintPy の依存に入っていない
- **[scipy の griddata（散らばった点からの補間）](Scipy-Griddata)** - 散布点から格子へ・点が 0 個のときの挙動が版で違う
- **[setuptools_scm（git タグからのバージョン決定）](Setuptools-SCM)** - 番号の決まり方・タグの無いクローンで `0.0.postN` になる落とし穴
- **[editable install（`pip install -e`）](Editable-Install)** - ソースを直接参照するインストール・反映されるもの／されないもの
- **[pre-commit（コミット前の自動チェック）](Pre-Commit)** - フックの流れ・自動修正後の再コミット・環境に紐づく注意点

</details>

<details>
<summary><b>MintPy のコードの仕組み</b> — MintPy 固有の関数・慣例</summary>

- **[ptime.progressBar（MintPy の進捗バー）](Ptime-ProgressBar)** - 作る・更新・閉じるの書き方・tqdm との違い

</details>

## プロジェクト情報

- **[MintPy-notes リポジトリ](https://github.com/rindguitar/MintPy-notes)** - 作業ログ（`logs/`）・環境スナップショット（`reference/`）・現在地（`docs/STATUS.md`）
- **[fork](https://github.com/rindguitar/MintPy)** / **[upstream](https://github.com/insarlab/MintPy)**
- **[公式ドキュメント](https://mintpy.readthedocs.io/)**

## 更新履歴

<details>
<summary>クリックで展開</summary>

- 2026-11-04: 追加 — [MintPy とは](MintPy-Overview)（公式チュートリアルを経験したうえでのおさらい）。[ドキュメントマップ](Documentation-Map)を作り直し
- 2026-10-28: 追加 — [視線方向（LOS）](Line-Of-Sight)（チュートリアルの「西が負」が沈下ではなく主に水平の動きだったことを GNSS で確かめた例）。[ドキュメントマップ](Documentation-Map)を作り直し
- 2026-10-28: 改訂 — [対流圏遅延と補正](Tropospheric-Delay) / [GNSS との比較](GNSS-Validation) に、補正を GNSS で評価した実例（`height_correlation` で本物の動きまで消えて GNSS と合わなくなった）を追記。[ドキュメントマップ](Documentation-Map)を更新
- 2026-10-28: 追加 — [対流圏遅延と補正](Tropospheric-Delay)（チュートリアルの結果で速度と標高に相関が見つかったのをきっかけに）。[ドキュメントマップ](Documentation-Map)を作り直し
- 2026-10-25: 追加 — 時系列解析のステップ 8 ページ（[干渉画像](Interferogram) / [基準点と基準日](Reference-Point) / [ネットワークの逆解析](Network-Inversion) / [位相アンラップの誤り](Phase-Unwrapping-Error) / [閉合位相の偏り](Closure-Phase-Bias) / [DEM 誤差](DEM-Error) / [GNSS との比較](GNSS-Validation) / [時間関数](Time-Function)）。[ドキュメントマップ](Documentation-Map)を作り直し（公式チュートリアル ARIA 版の振り返りで出てきた用語）
- 2026-10-15: 追加 — 初学者向けの用語 10 ページ（[レーダー座標と地理座標](Radar-Coordinates) / [ルックアップテーブル](Lookup-Table) / [ジオコーディング](Geocoding) / [切り出し（subset）](Subset) / [マルチルック](Multilook) / [コヒーレンス](Coherence) / [HDF5](HDF5) / [tqdm](Tqdm) / [scipy の griddata](Scipy-Griddata) / [ptime.progressBar](Ptime-ProgressBar)）。[ドキュメントマップ](Documentation-Map)を作り直し（upstream #850 の調査で出てきた用語）
- 2026-10-11: 追加 — [setuptools_scm](Setuptools-SCM) / [editable install](Editable-Install) / [pre-commit](Pre-Commit) / [ドキュメントマップ](Documentation-Map)（開発環境の構築時に調べたもの）

</details>
