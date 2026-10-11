# pre-commit（コミット前の自動チェック）

`git commit` の直前に、整形・静的チェックを自動で走らせる仕組み。
チェックの一覧はリポジトリの `.pre-commit-config.yaml` に書かれ、全員が同じチェックを使う。

## 流れ

```mermaid
flowchart TD
    A["git commit"]
    B[".git/hooks/pre-commit<br/>pre-commit install<br/>で生成されたもの"]
    C["各フックを実行<br/>対象はステージした<br/>ファイルのみ"]
    D["コミットされる"]
    E["コミット中止<br/>自動修正があれば<br/>ファイルが書き換わる"]

    A --> B
    B --> C
    C -->|"全部 Passed"| D
    C -->|"1 つでも Failed"| E
```

- 自動修正するフック（行末空白の削除、import の並べ替えなど）が Failed になった場合、
  ファイルはもう直っている。**`git add` し直して再度コミット**すれば通る
- 各フックは専用の仮想環境で動く。初回だけ構築に時間がかかり、`~/.cache/pre-commit/` に保存される

## よく使うコマンド

| コマンド | 意味 |
|---|---|
| `pre-commit install` | `.git/hooks/pre-commit` を生成する。クローンごとに 1 回 |
| `pre-commit run --all-files` | ステージ状態に関係なく全ファイルをチェック |
| `pre-commit autoupdate` | `.pre-commit-config.yaml` の各フックの版を最新にする |

## 注意: フックはインストールした Python に紐づく

`.git/hooks/pre-commit` には `pre-commit install` を実行した Python のパスが書き込まれる（`INSTALL_PYTHON=...`）。

- 良い点: 環境を activate していなくても `git commit` でフックが動く
- 注意点: その conda 環境を消すとフックが壊れる。環境を作り直したら `pre-commit install` もやり直す

## MintPy での実例（2026-10-11）

- フックは 3 系統: `pre-commit-hooks`（行末・巨大ファイル・構文など 12 個）、`isort`（import の並べ替え）、`pyupgrade`（古い書き方の近代化）
- `check-added-large-files` が `--maxkb=20` と厳しい。20 KB を超えるファイルは新規追加できない（画像と `src/mintpy/data/plate_boundary` は除外）
- `fail_fast: true` なので、最初に Failed になったフックで止まる
- upstream の PR では pre-commit.ci が同じチェックを走らせる（`autofix_prs: false` なので自動修正はしない）

## 関連

- 公式: https://pre-commit.com/
