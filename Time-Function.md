# 時間関数（time function）

**ひとことで:** 変位の時系列を、**単純な関数の足し算**（直線・季節変動・段差など）で表すこと。
「年に何 mm 動いているか（速度）」や「季節でどれだけ揺れるか」を数字にできる。

## よく使う関数

| 関数 | 表すもの | MintPy の設定（`mintpy.timeFunc.*`） / `timeseries2velocity.py` |
|---|---|---|
| 多項式 | 1 次 = 一定の速度、2 次 = 加速度（だんだん速く・遅くなる） | `polynomial`（既定 1 = 直線）/ `--poly` |
| 周期関数 | 1 年周期・半年周期の揺れ（地下水のくみ上げと回復など） | `periodic`（例 `1,0.5`）/ `--periodic` |
| 段差 | 地震や機器の交換など、ある日に急に変わる分 | `stepDate` / `--step` |
| 指数関数・対数関数 | 地震のあとにゆっくり続く動き | `exp` / `log` / `--exp`・`--log` |

画素ごとに最小二乗で当てはめる。

## MintPy では

- `smallbaselineApp.py --dostep velocity` は、既定では 1 次の多項式（直線）だけを当てはめて `velocity.h5` を作る
- 自分で関数を選ぶときは `timeseries2velocity.py` を直接使う

```bash
timeseries2velocity.py timeseries_demErr.h5 --poly 2 --periodic 1 -o velocityTimeFunc.h5
```

## チュートリアルでの実例（ARIA 版、5.1 節）

- `--poly 2 --periodic 1`（2 次の多項式 + 1 年周期）
- 出力 `velocityTimeFunc.h5` の dataset: `velocity`、`acceleration`、`annualAmplitude`、`annualPhase`、`intercept`、`residue` と、速度・加速度・切片の標準偏差（`velocityStd` など）
- 公式の課題（`workflows/README.md`）に「時間関数を自分で選んで当てはめる」がある

## 関連

- [ネットワークの逆解析](Network-Inversion) / [DEM 誤差](DEM-Error)（DEM 誤差の推定でも変位のモデルとして多項式を使う） / [GNSS との比較](GNSS-Validation)
