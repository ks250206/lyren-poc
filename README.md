# lyren-poc

[ks250206/zairyo](https://github.com/ks250206/zairyo)（Shiki 製・材料科学計算ライブラリ）のコア計算モジュール群を、[lyren-lang/lyren](https://github.com/lyren-lang/lyren)（Full dialect + Coda ネイティブコンパイラ）へ移植した PoC リポジトリです。

## クイックスタート

`lyren` のツールチェーン（`lyr`）をビルドして `PATH` に通した状態で、リポジトリルートから実行します。

```sh
lyr task check   # lint + ネイティブビルド + 全テストスイート実行
lyr check        # 全 24 ライブラリ + CLI の型・境界・停止性検証
lyr build --release
lyr run          # ネイティブ CLI デモを実行
```

`lyr run` の出力例（`zairyo` README 冒頭の Cu Kα₁ Scherrer 計算 `35.9 nm` を含む）：

```text
XRD Scherrer crystallite size: 35.9 nm (35.89387362682273 nm)
NaCl theoretical density: 2.163386269139962 g/cm^3
Photon energy (500 nm): 2.479683968664005 eV
TEM electron wavelength (200 kV): 0.025079340450548007 A
Raman temperature (Si 520 cm^-1): 303.0707707562151 K
Ruby R1 pressure (697.8 nm): 9.83739756467047 GPa
```

## 移植したモジュール（計 24 モジュール）

`zairyo/src/lib.shiki` が公開する主要 19 分野のコア計算に加え、物理定数・エラー型・線形回帰・全 118 元素テーブル・結晶格子を移植しています。

| モジュール | 内容 |
| --- | --- |
| `zairyo/constants.lyr` | SI 2019 / CODATA 2018 物理定数、IEEE 754 `is_finite` / `abs_f64` / 角度変換 |
| `zairyo/problem.lyr` | 所有型・ゼロアロケーションのエラー enum (`problem`) と `describe` |
| `zairyo/regression.lyr` | 中心化最小二乗法による直線フィット (`fit_line`, `predict`, RMS, $R^2$) |
| `zairyo/elements.lyr` | IUPAC 全 118 元素 + 重水素 `D` / 三重水素 `T` (`from_z`, `from_symbol`, `symbol_of`) |
| `zairyo/composition.lyr` | 組成解析（モル質量、原子分率、質量分率、理想混合エントロピー） |
| `zairyo/crystal.lyr` | 一般三斜晶の単位格子体積、`d_spacing`、Bragg 角、理論密度 `density_g_cm3` |
| `zairyo/xrd.lyr` | 装置幅補正、Scherrer 式、Williamson-Hall 解析、$(ω, 2θ) \leftrightarrow (Q_x, Q_z)$、LP 因子、Gauss プロファイル |
| `zairyo/optics.lyr` | 光子エネルギー変換、Kubelka-Munk、Tauc プロット、吸光度、複素誘電率 (`env.std.num.complex`) |
| `zairyo/eis.lyr` | 再帰的等価回路 ADT (`resistor`/`capacitor`/`inductor`/`cpe`/`warburg`/`series`/`parallel`)、`simulate`、RC 半円フィット (`fit_rc`) |
| `zairyo/pressure.lyr` | ルビー R1 圧力スケール 4 種、ダイヤモンドラマン端 2 種、Ragan 温度補正 (`ruby_at`) |
| `zairyo/thermal.lyr` | Kissinger 活性化エネルギー解析、結晶化度 |
| `zairyo/sorption.lyr` | BET 比表面積解析、標準吸着分子パラメータ |
| `zairyo/electrochem.lyr` | Tafel 解析、RHE 電位変換、iR 補償 |
| `zairyo/thermo.lyr` | 正則溶液混合ギブスエネルギー、臨界温度、Ellingham 交点、水の HER/OER 電位 |
| `zairyo/kinetics.lyr` | Arrhenius 則の評価・対数線形フィット |
| `zairyo/reliability.lyr` | Weibull 分布の破壊確率・分位点・寸法効果スケーリング |
| `zairyo/mechanics.lyr` | 公称→真応力ひずみ変換、Hollomon 加工硬化則フィット |
| `zairyo/tem.lyr` | 相対論的電子線ド・ブロイ波長 (`electron_wavelength`) |
| `zairyo/afm.lyr` | 表面粗さパラメータ ($S_a, S_q, S_z$) |
| `zairyo/sem.lyr` | 8-bit グレースケール画像の大津の二値化 (`otsu`) |
| `zairyo/xrr.lyr` | 鏡面運動量移行 $Q_z$、臨界角、理想 Fresnel 反射率 |
| `zairyo/raman.lyr` | Stokes / anti-Stokes 比によるラマン温度計測 |
| `zairyo/xafs.lyr` | 非等間隔 2 次 Lagrange 数値微分による XANES 吸収端 $E_0$ 検出 |
| `zairyo/discovery.lyr` | 多目的最適化の Pareto フロンティア抽出 (`pareto`) |

## テスト構成

`zairyo/src/materials_test.shiki` 等の数値検証ケースを 3 つの Lyren テストスイート（計 17 テストケース）へ移植し、ネイティブ実行で全件パスしています。

- `tests/diffraction_optics_eis.lyr` (6 passed)
- `tests/thermo_kinetics_pressure.lyr` (6 passed)
- `tests/materials_microscopy_discovery.lyr` (5 passed)

## Lyren 移植時の設計上の知見

1. **所有エラー型 (`problem`) の採用**: Lyren では `str` が借用スライスのため、ローカル `vec` を借用する関数が `result T str` を返すと借用チェッカのライフタイム制約に抵触します。ゼロアロケーションの所有 enum (`zairyo.problem.problem`) を使うことで、`alloc` エフェクトを増やさず安全にエラーを返せます。
2. **静的配列境界証明と停止性証明**: `when i < slice.len xs` やカウントダウン再帰（`left - 1`）を記述することで、Lyren の Tono SMT ソルバおよび停止性チェッカが `/ diverge` や `/ fail bounds` なしで安全性を静的に証明できます。
3. **標準数値モジュールの活用**: `env.std.math`、`env.std.math.angle`、`env.std.num.f64`、`env.std.num.complex` により高精度の浮動小数点・複素数演算がそのままネイティブ ELF（約 74 KiB）へコンパイルできました。
4. **PoC スコープ外としたもの**: `plot`（SVG 作図）、ファイル I/O・外部プロトコル（CIF/CSV/XML/TIFF/HDF5/OPTIMADE/QE/i-PI）、530 空間群・3,467 Wyckoff テーブル、大規模非線形最適化・FFT・分子動力学・フェーズフィールド（`zairyo` 全 43k LOC のうち高度な数値ソルバや外部依存を要する部分）。

## ライセンス

[MIT](LICENSE)（元ライブラリ [ks250206/zairyo](https://github.com/ks250206/zairyo) と同一）