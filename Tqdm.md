# tqdm（進捗バーのライブラリ）

**ひとことで:** 時間のかかるループに「いま何 % 終わったか」の進捗バーを付ける Python のライブラリ。
名前はアラビア語の taqaddum（「進歩」の意味）から。

## 使い方

ループの対象を `tqdm()` で包むだけ。

```python
from tqdm import tqdm

for item in tqdm(items):
    process(item)
```

```
 45%|████████████▌               | 45/100 [00:12<00:15,  3.62it/s]
```

完了した数・経過時間・残り時間の見込み・速度が自動で表示される。並列処理の完了待ちなどにも使える。

## MintPy での扱い

- MintPy の中で tqdm を使っているのは **`src/mintpy/lookup_geo2radar.py` だけ**
- しかし tqdm は MintPy の依存（`requirements.txt`）に**入っていない**。
  手元の環境では、`cdsapi`（気象データのダウンロードに使う、pyaps3 の依存）が tqdm に依存しているので、たまたま入っている
- メンテナは upstream #850 で「余計な依存を減らすため、MintPy 自身の進捗バー [`ptime.progressBar`](Ptime-ProgressBar) に置き換えてほしい」と依頼している

```bash
mamba repoquery whoneeds -n mintpy tqdm   # 誰が tqdm を必要としているかを調べる
```

## 関連

- [MintPy の進捗バー ptime.progressBar](Ptime-ProgressBar)
- 公式: https://tqdm.github.io/
