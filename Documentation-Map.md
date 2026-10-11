# ドキュメントマップ

全ページ間のリンク関係（Home とこのページを除く）。線は「どちらかがもう一方にリンクしている」ことを表す。
**ページを追加したりリンクを張り替えたら、この図も作り直す。**

最終更新: 2026-10-11（3 ページ / 1 本）

## 全体図

```mermaid
flowchart LR
    subgraph T["ライブラリ・ツールの仕組み"]
        SCM["setuptools_scm<br/>Setuptools-SCM"]
        EI["editable install<br/>Editable-Install"]
        PC["pre-commit<br/>Pre-Commit"]
    end
    SCM --- EI
```

## 孤立ページ

他のページと繋がっていないページ（Home からのみ辿れる）。

| ページ | 備考 |
|---|---|
| [pre-commit](Pre-Commit) | 現時点で関連する概念ページが無い |

## リンク一覧

| ページ A | ページ B |
|---|---|
| [setuptools_scm](Setuptools-SCM) | [editable install](Editable-Install) |
