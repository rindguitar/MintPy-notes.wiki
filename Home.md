# MintPy-notes wiki

[MintPy](https://github.com/insarlab/MintPy)（InSAR 時系列解析ツール）にコントリビュートするための用語集・調査メモ。
全ページの繋がりは **[ドキュメントマップ](Documentation-Map)** を参照。

**初めて読むなら:** [レーダー座標と地理座標](Radar-Coordinates) → [ルックアップテーブル](Lookup-Table) → [ジオコーディング](Geocoding)
→ [切り出し（subset）](Subset) / [マルチルック](Multilook) の順に読むと、upstream #850 の話（切り出したデータで緯度経度がずれる）まで追える。

## 技術ドキュメント

<details>
<summary><b>InSAR・MintPy の基礎</b> — 衛星画像の座標・品質の考え方。他の InSAR ソフトでも通じる知識</summary>

- **[レーダー座標と地理座標（radar / geo coordinates）](Radar-Coordinates)** - 衛星が撮ったままの格子と地図の格子・MintPy での見分け方
- **[ルックアップテーブル（lookup table）](Lookup-Table)** - 2 つの座標の対応表・ISCE 型と GAMMA 型の違い・値がどの格子の番号か
- **[ジオコーディング（geocoding）](Geocoding)** - レーダー座標から地図の格子への並べ直し・最近傍と線形補間
- **[切り出し（subset）](Subset)** - 範囲の指定方法・`SUBSET_XMIN` などの記録・開始位置を引き忘れるとずれる
- **[マルチルック（multilook）](Multilook)** - 画素をまとめて粗くする・ルック数・座標の尺度が変わる
- **[コヒーレンス（coherence）](Coherence)** - 位相の信頼度・空間コヒーレンスと時間コヒーレンス・コヒーレンス行列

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

- 2026-10-15: 追加 — 初学者向けの用語 10 ページ（[レーダー座標と地理座標](Radar-Coordinates) / [ルックアップテーブル](Lookup-Table) / [ジオコーディング](Geocoding) / [切り出し（subset）](Subset) / [マルチルック](Multilook) / [コヒーレンス](Coherence) / [HDF5](HDF5) / [tqdm](Tqdm) / [scipy の griddata](Scipy-Griddata) / [ptime.progressBar](Ptime-ProgressBar)）。[ドキュメントマップ](Documentation-Map)を作り直し（upstream #850 の調査で出てきた用語）
- 2026-10-11: 追加 — [setuptools_scm](Setuptools-SCM) / [editable install](Editable-Install) / [pre-commit](Pre-Commit) / [ドキュメントマップ](Documentation-Map)（開発環境の構築時に調べたもの）

</details>
