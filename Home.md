# MintPy-notes wiki

[MintPy](https://github.com/insarlab/MintPy)（InSAR 時系列解析ツール）にコントリビュートするための用語集・調査メモ。
全ページの繋がりは **[ドキュメントマップ](Documentation-Map)** を参照。

## 技術ドキュメント

<details>
<summary><b>ライブラリ・ツールの仕組み</b> — Python のパッケージングや開発ツール。MintPy 以外でも通じる知識</summary>

- **[setuptools_scm（git タグからのバージョン決定）](Setuptools-SCM)** - 番号の決まり方・タグの無いクローンで `0.0.postN` になる落とし穴
- **[editable install（`pip install -e`）](Editable-Install)** - ソースを直接参照するインストール・反映されるもの／されないもの
- **[pre-commit（コミット前の自動チェック）](Pre-Commit)** - フックの流れ・自動修正後の再コミット・環境に紐づく注意点

</details>

## プロジェクト情報

- **[MintPy-notes リポジトリ](https://github.com/rindguitar/MintPy-notes)** - 作業ログ（`logs/`）・環境スナップショット（`reference/`）・現在地（`docs/STATUS.md`）
- **[fork](https://github.com/rindguitar/MintPy)** / **[upstream](https://github.com/insarlab/MintPy)**
- **[公式ドキュメント](https://mintpy.readthedocs.io/)**

## 更新履歴

<details>
<summary>クリックで展開</summary>

- 2026-10-11: 追加 — [setuptools_scm](Setuptools-SCM) / [editable install](Editable-Install) / [pre-commit](Pre-Commit) / [ドキュメントマップ](Documentation-Map)（開発環境の構築時に調べたもの）

</details>
