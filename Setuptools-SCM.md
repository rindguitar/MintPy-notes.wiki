# setuptools_scm（git のタグからバージョンを決める仕組み）

Python パッケージのバージョン番号を、ソースに書かずに **git のタグと履歴から自動で決める** setuptools のプラグイン。
`pyproject.toml` で `dynamic = ["version"]` と宣言し、`[tool.setuptools_scm]` を置くと有効になる。

## 番号の決まり方

```mermaid
flowchart TD
    A["git describe 相当の<br/>情報を取る<br/>（直近のタグと<br/>その後のコミット数）"]
    B{"直近のタグの上に<br/>コミットがあるか"}
    C["タグそのもの<br/>例: 1.6.4"]
    D["タグ + 追加コミット数<br/>例: 1.6.4.post3"]
    E["タグが 1 つも無い<br/>0.0.postN<br/>N = 全コミット数"]

    A --> B
    B -->|"なし"| C
    B -->|"あり"| D
    A -->|"タグが見つからない"| E
```

- 番号の付け方は `version_scheme` で変わる。上は `post-release` の場合（MintPy が採用）
- `local_scheme = "no-local-version"` にすると、`+g9e0d46b2` のようなコミットハッシュの付記が消える
- 番号を計算するのは**ビルド・インストールのとき**。結果は `dist-info` の `METADATA` に書き込まれ、
  `importlib.metadata.version("<パッケージ名>")` で読める
- 単体でも計算できる: `python -m setuptools_scm --root <リポジトリ>`

## 落とし穴: タグの無いクローン

タグが無いとエラーにはならず、**`0.0.postN` という一見それらしい番号**が黙って付く。
タグが無くなる典型的な経路:

- GitHub で fork するときに「Copy the `main` branch only」を有効にした（既定で有効）
- `git clone --no-tags` や浅いクローン（`--depth 1`）

対処はタグを取ってくるだけ。

```bash
git fetch upstream --tags
```

## editable install との関係

[editable install](Editable-Install) でも番号は**インストールした時点で固定**される。
その後コミットしても `dist-info` の番号は変わらない。番号を更新したければ `pip install -e` をやり直す。

## MintPy での実例（2026-10-11 実測）

MintPy は番号を **2 か所で別々に**決めている。

| どこで | 仕組み | タグあり | タグなし |
|---|---|---|---|
| インストール時（`dist-info`） | setuptools_scm | `1.6.4.post3` | `0.0.post2780` |
| import 時（`mintpy.__version__`） | `src/mintpy/version.py` が `git describe --tags` を直接実行 | `1.6.4.post3` | `1.6.4`（失敗を握りつぶし、ハードコードの最新リリースを返す） |

タグが無いと 2 つの番号が食い違い、どちらもエラーを出さない。
import 時の番号は毎回 `git describe` するのでコミットに追従するが、インストール時の番号は追従しない。

## 関連

- [editable install](Editable-Install)
- 公式: https://setuptools-scm.readthedocs.io/
