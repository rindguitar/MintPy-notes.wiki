# ptime.progressBar（MintPy の進捗バー）

**ひとことで:** MintPy が自前で持っている進捗バー。外部のライブラリ（[tqdm](Tqdm) など）に頼らずに、ループの進み具合を表示する。

## 場所

- 実体: `src/mintpy/objects/progress.py` の `progressBar` クラス
- `src/mintpy/utils/ptime.py` が `from mintpy.objects.progress import progressBar` で読み込んでいるので、
  コードの中では `ptime.progressBar` として使うのが慣例

## 使い方

tqdm と違い、**作る → 1 回ごとに更新 → 閉じる** の 3 段階を自分で書く。

```python
from mintpy.utils import ptime

prog_bar = ptime.progressBar(maxValue=num_file)    # 1. 全体の数を渡して作る
for i, fname in enumerate(file_list):
    process(fname)
    prog_bar.update(i + 1, suffix=fname)           # 2. 何個目まで終わったか（1 始まり）と添える文字
prog_bar.close()                                   # 3. 閉じる（改行される）
```

```
[=======================  50%                       ] lines 250/254    0s /     0s
```

（統合テストのログから。右端は経過秒 / 残り秒の見込み）

| 引数 | 意味 |
|---|---|
| `maxValue` | 全体の数（既定 100） |
| `prefix` | バーの前に付ける文字 |
| `totalWidth` | バーの幅（既定 70 文字） |
| `print_msg` | `False` にすると表示しない（`--noverbose` などと連動させる） |

使用例: `src/mintpy/prep_fringe.py`、`src/mintpy/unwrap_error_bridging.py`。

## tqdm との比べ方

| | [tqdm](Tqdm) | ptime.progressBar |
|---|---|---|
| 依存 | 外部ライブラリ（MintPy の依存に無い） | MintPy の中にある |
| 書き方 | `for x in tqdm(items)` の 1 行 | 作る・更新・閉じるを自分で書く |
| 並列処理の完了待ち | `tqdm(as_completed(futures))` でそのまま使える | ループの中で `update()` を呼ぶ形に書き直す |

upstream #850 でメンテナが求めているのは、`lookup_geo2radar.py` の tqdm をこちらに置き換えること。

## 関連

- [tqdm](Tqdm)
