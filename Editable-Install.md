# editable install（`pip install -e`）

パッケージを `site-packages` に**コピーせず**、ソースのディレクトリを参照させるインストール方法。
ソースを編集すると、再インストールなしで次の import から反映される。開発中のパッケージに使う。

```bash
python -m pip install -e <ソースのディレクトリ>
```

## 通常のインストールとの違い

```mermaid
flowchart TB
    %% 宣言の順と左右が逆になる（E を先に書くと N が左に来る）。描いて確認済み
    subgraph E["editable install"]
        direction TB
        P2["site-packages/<br/>__editable__.pkg.pth"] -.->|"パスを指すだけ"| S2["ソース<br/>src/pkg/"]
    end
    subgraph N["通常のインストール"]
        direction TB
        S1["ソース<br/>src/pkg/"] -->|"コピー"| P1["site-packages/pkg/"]
    end
```

- 通常のインストールではコピーが import されるので、ソースを直しても反映されない
- editable install では `site-packages` に置かれるのは `.pth` ファイルと `dist-info` だけ。
  `.pth` は Python の起動時に読まれ、書かれたパスが `sys.path` に足される

## 反映されるもの・されないもの

| 変更 | 反映 | 理由 |
|---|---|---|
| `.py` の中身 | 次の import から反映 | ソースを直接読んでいるため |
| 新しい `.py` ファイルの追加 | 反映 | ディレクトリごと参照しているため |
| `pyproject.toml` の依存関係 | **反映されない** | インストール時にしか解決しない |
| entry point（コマンド名）の追加 | **反映されない** | `bin/` のスクリプトはインストール時に生成される |
| バージョン番号（`dist-info`） | **反映されない** | インストール時に固定（[setuptools_scm](Setuptools-SCM)） |

反映されないものを変えたら `pip install -e` をやり直す。

## MintPy での実例（2026-10-11）

```
~/miniforge3/envs/mintpy/lib/python3.14/site-packages/
  __editable__.mintpy-1.6.4.post3.pth    中身は「~/MintPy/src」の 1 行
  mintpy-1.6.4.post3.dist-info/
```

- `import mintpy` は `~/MintPy/src/mintpy/__init__.py` を読む
- ソース側に `src/mintpy.egg-info/` が生成されるが、MintPy の `.gitignore` に `*.egg-info/` があるので作業ツリーは汚れない
- `smallbaselineApp.py` などのコマンドは entry point（`pyproject.toml` の `[project.scripts]`）として環境の `bin/` に生成される

## 関連

- [setuptools_scm](Setuptools-SCM)
- 公式: https://setuptools.pypa.io/en/latest/userguide/development_mode.html
