# 異なる行使日・満期を持つBermudanスワップションの格子計算

同一市場の1,000取引について、**校正を1回行い、取引別の価格と73方向の市場感応度を一括計算する**。短期金利には1因子のSABR型局所分散モデルを使う。銘柄ごとに行使日や支払日が異なっても、同じ係数区間で同じ長さだけ進む計算を共有できる。

合成市場の試験では、最終満期が全件異なり、中間の支払日にもずれがある場合、校正から73,000個の感応度の出力までの中央値は **3.97秒** だった。市場に共通の計算を済ませた後の追加時間は **1.47秒**。計測条件と検算結果を後半に示す。

- [実行手順](#run)
- [モデルと固定格子](#grid)
- [市場の校正](#fit)
- [取引日程の分解と価格評価](#events)
- [逆伝播と再校正感応度](#risk)
- [計測条件と検算](#results)
- [付録　実行用Pythonコード](#source)

<a name="run"></a>
## 1. 実行手順

付録の4つのコードブロックを、それぞれの見出しにある名前で同じディレクトリに保存する。外部の市場データは不要。

| ファイル | 主な関数 | 役割 |
|---|---|---|
| `market.py` | `one_step`、`layer`、`build`、`smiles`、`fit`、`implicit` | 三項格子、欧州型の校正、再校正に必要な行列 |
| `events.py` | `plan`、`powers`、`shifts`、`price_grad`、`run_books` | 異なる日程、価格の後退計算、逆伝播 |
| `bench.py` | `calc` | 同一市場で7ケースを計測し、価格・感応度・日程を保存 |
| `verify.py` | `reference`、`prices_masks`、`verify` | 逐次計算と上下再校正による検算 |

### Markdownからコードを取り出す

リポジトリのルートで次を実行すると、付録から4ファイルを新しい作業ディレクトリへ書き出せる。既存の同名ディレクトリは上書きしない。

```bash
python - <<'PY'
from pathlib import Path
import re

doc = Path("docs/bermudan-lattice-implementation.md").read_text(encoding="utf-8")
blocks = re.findall(r"^```python\n# file: (\w+\.py)\n(.*?)^```$", doc, re.M | re.S)
assert len(blocks) == 4
assert {name for name, _ in blocks} == {"market.py", "events.py", "bench.py", "verify.py"}
out = Path("bermudan-example")
out.mkdir(exist_ok=False)
for name, source in blocks:
    (out / name).write_text(source, encoding="utf-8")
PY
cd bermudan-example
```

Python 3.12の環境を用意し、コードの保存先で実行する。

```bash
python -m pip install numpy==2.3.5 scipy==1.17.0
python bench.py --out results --repeat 5
python verify.py --root results
```

`bench.py` は初回の計算を計時集計から除く。出力先の同名ファイルは書き換えるため、比較結果を残す場合は別のディレクトリを指定する。`market.py` はNumPyの読み込み前にBLASとOpenMPを各1スレッドに設定する。

### 自分の取引を評価する

日付は1年を512等分した整数で指定する。次の取引は480と874で行使でき、617、874、1,024で固定クーポンを支払う。固定金利は2%、ペイヤーである。

```python
import market as m
import events as e

x, ctx, system, diag = m.calibrate()
book = [e.Trade(dates=(480, 617, 874, 1024),
                exercise=(True, False, True), k=0.02, side=1.0)]
pv, g, risk, seconds = e.run_books(book, x, m.Z0, ctx, system)
print(pv[0], risk[0, :63].sum(), risk[0, 63:].sum())
```

`dates` の先頭は初回行使日、残りは固定支払日で、末尾が最終満期。`exercise` は最終日を除く各日付に対応する。`side` はペイヤーで +1、レシーバーで −1。価格は元本1当たりの値を $10^{-4}$ で割った元本bp、各感応度は入力1 bp当たりの元本bpで返す。ボラ63列の和と金利10列の和は、それぞれの入力群を平行に動かす方向の一次感応度である。

この例の出力は、価格が約25.673188元本bp、全ボラの感応度が約0.460245、全ゼロレートの感応度が約0.513303となる。

<a name="grid"></a>
## 2. モデルと固定格子

### 2.1 状態変数と局所分散

時間は年、金利は小数とする。リスク中立測度で短期金利を $r_t=\phi(t)+X_t$ と置く。確定的なシフト $\phi$ は初期割引曲線に合わせる。区間 $j$ の状態方程式は

$$
dX_t=-\kappa_j X_t\,dt+\sqrt{v_j(X_t)}\,dW_t,\qquad X_0=0.
$$

格子点の状態を $\xi$、$y=\min(b,\max(-b,\xi))$ とし、区間添字を省くと

$$
C(y)=(1+y/s)^\beta,\qquad
u(y)=\int_0^y\frac{dz}{C(z)},\qquad
v(\xi)=C(y)^2\left[(\nu u(y)+\rho\alpha)^2+(1-\rho^2)\alpha^2\right].
$$

分散を評価する引数だけを制限し、ドリフト $\mu=-\kappa\xi$ には元の状態を使う。`cu` は $u$ の積分を `log1p` と `expm1` で評価する。$\beta=1$ では $u=s\log(1+y/s)$ を使う。

| 設定 | 値 |
|---|---|
| 初期カーブ | 連続複利2%のフラット、単一通貨・単一カーブ |
| 尺度とクリップ幅 | $F_0=e^{0.02}-1$、$s=F_0+0.02$、$b=0.02$ |
| 状態格子 | $[-0.10,0.10]$ の201点、$h=0.001$ |
| 係数の適用 | 0～8年は1年ごとに8区間、8～10年は同一の第9区間 |
| 固定係数 | $j=0,\ldots,8$ に対し $\kappa_j=0.02+0.0015j$、$\beta_j=0.45+0.01j$ |
| 校正範囲 | $0.003\le\alpha\le0.0085$、$-0.65\le\rho\le0.65$、$0.08\le\nu\le0.35$ |

### 2.2 分散補正と負の確率の防止

内点の三項格子で $a=|\mu|h$ とする。補正前の小さい方の枝は $(v-a)\Delta t/(2h^2)$ なので、$v<a$ のときは時間刻みだけを小さくしても符号が変わらない。そこで一次モーメントを保ち、単位時間当たりの二次モーメントを次のように補正する。

$$
\widetilde v=
\begin{cases}
v+a\left(1-\dfrac{v}{3a}\right)_+^3 & a>0,\\
v & a=0.
\end{cases}
$$

この三次式は、$t=v/a$ として $\widetilde v/a=t+g(t)$ と置き、$t=0$ で値を1、傾きを0とし、接続点 $c$ で $g,g',g''$ をゼロにする最小次数の多項式から得られる。$g(t)=A(c-t)^3$ と置けば $Ac^3=1$、$3Ac^2=1$ より $c=3$、$A=1/27$ となる。

`one_step` では $v<3a$ のときだけ $z_v=v/(3a)$ を計算する。小さい枝の計算での桁落ちを避けるため、差を因数分解して使う。

$$
(e,d_v)=(\widetilde v-a,\partial_v\widetilde v)=
\begin{cases}
(a z_v^2(3-z_v),\,z_v(2-z_v)) & v<3a,\\
(v-a,\,1) & v\ge 3a.
\end{cases}
$$

$$
p^\pm=\frac{e+2\max(\pm\mu h,0)}{2Nh^2},\qquad
p^0=1-p^+-p^-,\qquad \Delta t=1/N.
$$

$e\ge0$ なので左右の枝は非負。自己遷移の非負性には $Nh^2\ge\widetilde v$ が必要である。$0<b<s$、$0\le\beta\le\beta_+$ の下で $C\le2^{\beta_+}$、$C|u|\le2^{\beta_+}b$。後者は積分内の比 $C(y)/C(z)$ を上から抑えて得る。さらに $\widetilde v\le\max(v,3a)$ より、状態範囲の半幅を $X_{\max}$ として

$$
U=\max\left(2^{2\beta_+}(\alpha_++\nu_+b)^2,\ 3\kappa_+X_{\max}h\right),
\qquad N h^2\ge U
$$

が全許容範囲での十分条件になる。ここで添字 $+$ は係数上限を表す。この例では $\lceil U/h^2\rceil=501$ で、二乗法に適する最小の2のべきとして **512** を選ぶ。

両端では外向きの枝とその微分を自己遷移に加える。内点の変位の平均は $\mu\Delta t$、分散は $\widetilde v\Delta t-\mu^2\Delta t^2$ になる。端点ではモーメントが変わる。非負性だけでは打切り誤差や行使境界での誤差は評価できない。

### 2.3 年次行列の構築と再利用

$P_j$ を推移行列、$M_j=\operatorname{diag}(e^{-\xi/N})P_j$ をシフト前の割引行列とする。係数 $\theta$ の微分を $D=\partial_\theta W$ と書けば、二乗時の同時更新は

$$
(W,D)\ \longleftarrow\ (W^2,\ DW+WD).
$$

`layer` は $W=M_j$ から9回二乗し、年次行列と当該区間の3枚の微分を保持する。更新には二乗前の値を用いる。$\kappa,\beta,s$ を固定するので、左右の確率の係数微分は共通で $d_v\,\partial_\theta v/(2Nh^2)$ となる。

`lru_cache(maxsize=32)` のキーは区間番号と規格化係数3個。1区間だけを変える差分計算では残りの年次行列を再利用できる。割引シフト、状態価格、割引債は影響を受けるため再計算する。格子や固定係数などキーにない設定を変える場合は `layer.cache_clear()` が必要となる。付録の実装は年512分割・最長10年に固定している。

<a name="fit"></a>
## 3. 市場の校正

### 3.1 合成クォートとパラメータ

欧州型スワップションの行使日を1～9年、スワップ終期を10年に統一する。各満期の $K-F$ は −100、−50、−25、0、25、50、100 bp。満期を先、金利差を後の順に63個の年率正規ボラ $q$ を並べる。`market` はシフト付きSABRの距離を使った合成入力を生成する。

区間ごとの $(\alpha,\rho,\nu)$ を $(0.001,0.35,0.14)$ で成分ごとに割り、27要素のベクトル $x$ とする。上下限も同じ尺度で割る。`starting_point` は基準市場でHull–Whiteとスマイルの形状から事前に求めた初期値を使用する。任意の市場に対する初期値の再推定は行わない。

### 3.2 初期カーブと欧州型価格

$z_i$ を1～10年の連続複利ゼロレート（bp）、$\epsilon=10^{-4}$ として $P_i=\exp(-i\epsilon z_i)$、$P_0=1$ と置く。$W_i$ は年 $i$ から $i+1$ までのシフト前の割引行列。原点に単位質量を置いた状態価格を $\pi_0$ とする。

$$
y_i=W_i^\top\pi_i,\qquad
c_i=\frac{P_{i+1}}{\mathbf 1^\top y_i},\qquad
\pi_{i+1}=c_i y_i.
$$

この更新で $\mathbf 1^\top\pi_i=P_i$ が成立する。`build` は係数27列と金利10列の微分を同時に運び、$c_i$ も微分する。続いて年次割引行列 $c_iW_i$ で終期の割引債 $B_i$ と残存年金現価 $A_i$ を後退計算する。

$$
B_{10}=\mathbf 1,\quad A_{10}=0,\quad
B_i=c_i W_i B_{i+1},\quad A_i=c_iW_i(A_{i+1}+\mathbf 1).
$$

欧州型ペイヤー価格は $\pi_i^\top(\mathbf 1-B_i-K A_i)_+$。当初年金現価で割った後、`scipy.optimize.brentq` でBachelierの標準偏差を区間 $(0,0.50)$ から逆算して年率に直す。ヤコビ行列は価格と年金現価の微分を使い、年率ボラに対するベガで割って求める。価格が本源的価値以下、または根が区間にないときは停止する。

### 3.3 最適化ルーチン

モデル正規ボラを $f(x,z)$、残差を $r=f-q$ とし、`scipy.optimize.least_squares` のTrust Region Reflective法で解く。

$$
\min_{x_{\min}\le x\le x_{\max}} \frac12 r^\top r .
$$

| 項目 | 実装 |
|---|---|
| アルゴリズム | `method="trf"`、上下限付き、等ウェイト |
| 一階微分 | 格子の前進微分による63行27列のヤコビ行列 |
| 停止条件 | `ftol=xtol=gtol=2e-12`、`max_nfev=30` |
| 重複計算の削減 | `fit` 内の `pair` が同じ試行点の残差と微分を同時に返す |
| 基準市場の結果 | 残差評価7回、校正RMSE 0.01753245 bp、自由変数27個 |

`sol.success` に加えて、後述の `implicit` で停留条件と制約の符号を確認する。校正銘柄のストライクは金利変動時にも $K-F$ を固定するため、$dK=dF$ が必要になる。約定済みのBermudanでは契約金利 $K$ を固定する。両方でモデルの尺度 $s$ は固定する。

<a name="events"></a>
## 4. 取引日程の分解と価格評価

### 4.1 同じ長さの区間をまとめる

取引ごとに、隣り合う支払日の間を年境界で切る。`powers` は各係数区間について $M_j^{2^k}$ とその微分を $k=0,\ldots,9$ まで用意する。`plan` は切り分けた各区間の長さを2進展開し、**年・その年の中での区間の順番・指数 $k$** をキーとして処理をまとめる。開始日が異なっても、シフト前の同じ行列を適用できる。年内の順番をキーに含めることで、同じ取引の計算順序を保つ。

先の取引の最初の区間を例に取る。480から617までは137ステップで、その途中の512で係数が変わる。

| 区間 | 長さ | 時刻順に適用する区間の長さ | 取引上のイベント |
|---|---:|---|---|
| 480～512 | 32 | 32 | 左端480で行使可能 |
| 512～617 | 105 | 1、8、32、64 | 右端617で固定クーポンを支払う |

後退計算では表の右端から左へ進む。クーポンは本来の計算期間を使い、$0.02\times137/512$ を617で一度だけ加える。年境界512や2進展開で生じた途中の点には、支払いや行使機会を追加しない。この区別が不規則な日程で重要になる。

### 4.2 日付ごとの割引シフトを分離する

$W(t,u)$ をシフト前の割引行列の積、$e_0$ を状態原点の単位ベクトルとする。シフト前の状態価格 $\tau_t$ と、初期カーブを再現する倍率 $\chi_t$ を

$$
\tau_t=W(0,t)^\top e_0,\qquad
\chi_t=\frac{P(0,t)}{\mathbf 1^\top\tau_t}
$$

と定める。シフト後の区間行列は $(\chi_u/\chi_t)W(t,u)$ である。`events.shifts` の `H` がこの $\chi$ に対応する。年の途中の $P(0,t)$ は隣接する年次の対数割引因子を線形補間する。

`shifts` では全イベントの整数時刻と512の最大公約数を刻みとし、状態価格を前に送る。刻みが8以下では疎行列形式のCSRを利用する。各イベント日に $\chi_t$ と37成分の微分を保存し、初回行使日に限って $\tau_t$ とその係数微分も残す。$\tau_t$ は確定シフトを除いているため、尺度を固定したときはゼロレートに直接依存しない。

### 4.3 利付債とオプションを同時に戻す

単一カーブで変動脚が行使日に額面でリセットされるとする。$Z_t$ は固定利付債の当日支払い後の価値に $\chi_t$ を掛けたもの、$V_t$ はオプション価値に $\chi_t$ を掛けたもの。クーポンの利息計算期間を $\delta_u$、最終支払日を $T$ とし、固定脚に比較用の額面を加えたキャッシュフローを $\gamma_u=K\delta_u+\mathbf 1_{\{u=T\}}$ とする。支払日のない分割点では $\gamma_u=0$。

終端は $Z_T=V_T=0$。満期元本は $\gamma_T$ に含める。$s_{\rm trade}$ は売買方向とする。

$$
\begin{aligned}
Z_t &= W(t,u)\left(Z_u+\gamma_u\chi_u\mathbf 1\right),\\
C_t &= W(t,u)V_u,\\
E_t &= s_{\rm trade}(\chi_t\mathbf 1-Z_t),\\
V_t &=
\begin{cases}
\max(C_t,E_t) & t \text{ が行使日},\\
C_t & \text{その他}.
\end{cases}
\end{aligned}
$$

初回行使日を $t_1$ とすると、現在価値は $\tau_{t_1}^\top V_{t_1}$。時刻0まで個別に戻す処理を、初回行使日ごとの共通の状態価格との内積に置き換えている。

数式では状態を列ベクトルで表す。`price_grad` は配列を `(取引, 2, 状態)` とし、中央の軸はオプションと利付債の順とする。対象取引を取り出して `(2 × 対象件数, 201)` に変形し、右から `W.T` を掛ける。

<a name="risk"></a>
## 5. 逆伝播と再校正感応度

### 5.1 行使判断に沿って勾配を戻す

`price_grad` は区間行列に入れる直前の値と行使マスクを保存する。行使は $E_t>C_t$ のときだけ選び、同値では継続を選ぶ。初期の随伴変数は $\bar V_{t_1}=\tau_{t_1}$、$\bar Z_{t_1}=0$。直接微分には $(d\tau_{t_1})^\top V_{t_1}$ も加える。

時刻順に、行使マスク $m_t$ と要素積 $\odot$ を使って

$$
b_E=s_{\rm trade}(m_t\odot\bar V_t),\qquad
b_C=(1-m_t)\odot\bar V_t,\qquad
b_Z=\bar Z_t-b_E
$$

を求める。$W=W(t,u)$、$Y=Z_u+\gamma_u\chi_u\mathbf 1$ とおく。区間ごとの価格微分への寄与は

$$
\begin{aligned}
&(\mathbf 1^\top b_E)d\chi_t + b_C^\top(dW)V_u+b_Z^\top(dW)Y\\
&\quad+\gamma_u(\mathbf 1^\top W^\top b_Z)d\chi_u.
\end{aligned}
$$

次の随伴変数は $\bar V_u=W^\top b_C$、$\bar Z_u=W^\top b_Z$ となる。各区間で $dW$ に必要なのは3枚である。ゼロレートや他区間の係数への依存は、初回状態価格と $d\chi$ を通じても伝わる。

### 5.2 校正解の移動を含める

固定した上下限制約の下で、近傍で有効制約と行使判断が変わらないとする。自由変数の添字を $I$、$G=\partial_{(x,z)} f$、$J=G_{:,I}$ とする。損失 $L=r^\top r/2$ の停留条件を微分すると

$$
H\,dx_I=J^\top dq-R\,dz,\qquad
H=\nabla^2_{x_I x_I} L,\quad R=\partial_z\nabla_{x_I} L.
$$

`market.implicit` はまず $J^\top G$ を作り、各自由変数 $p$ に対応する行に次の残差二階項を加える。

$$
r^\top\frac{G(x+\delta e_p,z)-G(x-\delta e_p,z)}{2\delta},
\qquad \delta=10^{-4}.
$$

差分幅は規格化した係数の単位。自由変数列を取り出して対称化すると $H$、末尾10列が $R$ になる。ここでの `H` は損失のヘッセ行列を表す。微分対象が27変数なら最大54回の追加のヤコビ行列評価が必要で、この計算を全取引で共有する。

| 検査 | 数値例の判定 |
|---|---|
| 制約の判定 | 規格化座標で上下限までの距離が $10^{-8}$ 未満 |
| 有効制約 | 下限の勾配は $10^{-7}$ 超、上限は $-10^{-7}$ 未満 |
| 自由変数 | 勾配の最大絶対値が $10^{-5}$ 以下で、上下限までの距離が $\delta$ より大きい |
| ヘッセ行列 | 最小固有値が正、最大固有値と最小固有値の比が $10^{10}$ 以下 |

条件を満たさないときは例外を返す。制約の切替や行使境界をまたぐ有限幅の損益は、変更後の市場で校正と行使判断をやり直して評価する。

### 5.3 全取引を一度の連立方程式で処理する

`g` の各列は1取引の直接微分で、先頭27行が規格化係数、末尾10行がゼロレートである。

```python
lam = np.linalg.solve(H, g[free])
risk = np.vstack([J @ lam, g[27:] - R.T @ lam]).T
```

| 出力 | 1,000取引の形状 | 単位・並び |
|---|---:|---|
| `pv` | 1,000 | 元本bp |
| `g` | 37 × 1,000 | 規格化係数27行、ゼロレート10行 |
| `risk[:, :63]` | 1,000 × 63 | 満期と金利差の順。市場正規ボラ1 bp当たりの元本bp |
| `risk[:, 63:]` | 1,000 × 10 | 1年から10年の順。ゼロレート1 bp当たりの元本bp |

<a name="results"></a>
## 6. 計測条件と検算

### 6.1 日程が異なる場合の実行時間

Intel Xeon Platinum 8573C、Linux x86_64、Python 3.12.16、NumPy 2.3.5、SciPy 1.17.0、OpenBLAS 0.3.30、倍精度、BLAS・OpenMP各1スレッド。初回の実行後、順序を変えて5回計測した。乱数は `numpy.random.default_rng(714)` で生成する。

各反復で年次行列のキャッシュを消去し、市場の校正と再校正微分の準備を1回行う。表の追加時間は日程の分割、必要な行列とシフトの準備、取引の評価、逆伝播、市場感応度への変換を含む。合計は同じ反復の共通時間と追加時間の和。入力生成、入出力、独立した差分検算は除く。

| ケース | 日程 | 満期の種類 | 初回計測の追加時間（秒） | 初回計測の合計（秒） | 再計測の合計（秒） |
|---|---|---:|---:|---:|---:|
| `control` | 10年満期・共通年次日程に特化 | 1 | 0.09 | 2.64 | 2.77 |
| `original` | 同じ取引を汎用の計算法で処理 | 1 | 0.18 | 2.73 | 2.85 |
| `annual` | 年次日程、最終満期3～10年 | 8 | 0.11 | 2.65 | 2.80 |
| `aligned` | 四半期の境界に揃えた混合日程 | 32 | 0.44 | 2.98 | 3.11 |
| `staggered` | 取引ごとに日程全体を平行移動 | 1,000 | 1.07 | 3.64 | 3.74 |
| `adjusted` | さらに中間支払日を個別に調整 | 1,000 | 1.47 | 3.97 | 4.14 |
| `quarterly` | 全件四半期払い・四半期行使、中間日も調整 | 1,000 | 2.00 | 4.60 | 4.84 |

各列は独立に集計した中央値。`control` は校正時の年次の割引債と年金現価を再利用する。`original` は同じ取引に個別日程用のアルゴリズムを適用し、実装間の一致を検査するためのケースである。

**日付だけの影響**を見るには、`aligned`、`staggered`、`adjusted` を比較する。3ケースとも年払い225件、半年払い512件、四半期払い263件で、固定金利・売買方向・延べ7,937回の行使機会・12,084回の支払いを揃えた。

- 1年を256等分した仮想の日付から、2年超10年以下の最終満期を重複なしで1,000個抽出した。`aligned` は各満期を次の四半期境界に切り上げた日程を使う。
- `staggered` では各契約の日程全体を移動して、抽出した最終満期に戻す。`adjusted` では初回行使日と最終満期を固定したまま、各中間日を最大で前後 $2/256$ 年ずらす。利息計算期間も実際の差に合わせる。
- `adjusted` の異なるイベント日は2,285日。区間を分解した後の行列適用は取引別に延べ59,832個で、`plan` が341組にまとめた。`aligned` は14,782個を64組にまとめた。日付の分散で追加時間が増える理由を、満期数と処理する区間の両方から確認できる。

`adjusted` の最初の5回の合計は3.84～4.41秒、付録のコードを用いた別の5回は4.07～4.51秒だった。付録のコードには日程と推移確率の入力検査を追加した。7ケースすべてについて、両計測の初回保存値の校正係数、価格と感応度は一致した。実行時間は負荷と数値演算環境で変動する。

### 6.2 価格とリスクの照合

| 比較 | 検証範囲 | 最大絶対差 |
|---|---|---:|
| 共通日程の専用計算と汎用計算 | 1,000価格 | $7.96\times10^{-12}$ 元本bp |
| 同じ2方式の市場感応度 | 73,000要素 | $1.34\times10^{-13}$ 元本bp/bp |
| 1ステップずつ割り引く独立計算と汎用計算 | 4ケース各16件、計64価格 | $6.32\times10^{-11}$ 元本bp |
| 上下再校正、5年満期ATMボラ | `adjusted` の1,000取引 | $1.69\times10^{-4}$ 元本bp/bp |
| 上下再校正、1年ゼロレート | 同上 | $3.85\times10^{-8}$ 元本bp/bp |
| 上下再校正、10年ゼロレート | 同上 | $4.18\times10^{-8}$ 元本bp/bp |

`verify.py` では半幅0.001 bpで3方向を検算した。いずれも基準・上下の行使マスクに切替はなかった。異なる日程の全73方向に対して差分検算を実施したわけではない。逐次計算との照合は同じ格子上での計算手順を検証する。連続時間の価格誤差を測るには、格子幅や状態範囲を独立に変更する必要がある。

### 6.3 実行結果の保存先

| `--out` 配下のファイル | 内容 |
|---|---|
| `times.csv`、`median.csv` | 試行ごとの時間と、その中央値・範囲。`increment` は追加時間、`total` は合計 |
| `calendar.csv`、`books.json` | 各取引の日付列と行使可否、日程の種類数、総行使・支払回数 |
| 各ケースの `.npz` | 計測第1回の規格化係数 `x`、価格 `pv`、市場感応度 `risk` |
| `environment.json`、`checks.json` | 実行環境と `verify.py` が出力する照合結果 |

### 6.4 適用上の注意

このベンチマークは、同じ10年終期の市場スマイルを使って校正した単一のモデルで全取引を評価する。異なる終期の市場スマイルへの適合は別途検査する必要がある。複数通貨・複数カーブ、実際の休日規則、通知期間、決済の遅れ、既に確定した変動金利、スプレッドは対象外である。

ポートフォリオを増やすと、逆伝播のために保存する値と行使マスクが増える。メモリが制約になる場合は、同じ市場の `x`、`ctx`、`system` を共有し、取引を分けて評価できる。分割ごとに `run_books` を呼ぶと年内行列とシフトを再計算するため、繰り返し使うときは `powers` の結果と必要な日付の状態価格を共有する。

<a name="source"></a>
## 付録　実行用Pythonコード

各見出しを開くとソース全体を確認できる。簡単な動作確認には `python bench.py --out quick --repeat 1` と `python verify.py --root quick` を使う。

<details>
<summary><code>market.py</code>　市場・格子・最適化ルーチン</summary>

```python
# file: market.py
"""10年物の合成市場、分散補正付き格子、校正、再校正を含む感応度。"""
import os
for name in ('OPENBLAS_NUM_THREADS', 'OMP_NUM_THREADS', 'MKL_NUM_THREADS'):
    os.environ[name] = '1'
from functools import lru_cache
from time import perf_counter as clock
import numpy as np
from scipy.special import ndtr
from scipy.optimize import brentq, least_squares

BP = 0.0001
F0 = np.expm1(0.02)
S, B, X = (F0 + 0.02, 0.02, 0.1)
M = 201
L = 100
N = 512
h = X / L
grid = h * np.arange(-L, L + 1)
J9 = np.arange(9)
KAPPA = 0.02 + 0.0015 * J9
BETA = 0.45 + 0.01 * J9
A0, CORR, ETA = ((55 + 0.65 * J9) * BP, -0.25 + 0.015 * J9, 0.17 + 0.001 * J9)
SCALE = np.array([0.001, 0.35, 0.14])
LOW, HIGH = (np.array([0.003, -0.65, 0.08]), np.array([0.0085, 0.65, 0.35]))
BOUNDS = (np.tile(LOW / SCALE, 9), np.tile(HIGH / SCALE, 9))
SHIFT = np.array([-100, -50, -25, 0, 25, 50, 100])
YEAR = np.minimum(np.arange(10), 8)
T = np.arange(1.0, 11.0)
PI2 = np.sqrt(2 * np.pi)
E37 = np.eye(37)
Z0 = np.full(10, np.log1p(F0) / BP)
upper = max(2 ** (2 * max(BETA)) * (HIGH[0] + HIGH[2] * B) ** 2,
            3 * max(KAPPA) * X * h)
if not (S > B > 0 and M == 2 * L + 1 and N == 512 and N * h * h >= upper):
    raise ValueError('Check the grid and parameter bounds')


def cu(y, beta):
    t = np.log1p(np.asarray(y) / S)
    b = 1.0 - np.asarray(beta)
    return (np.exp(beta * t), np.where(b == 0, S * t, S * np.expm1(b * t) / np.where(b == 0, 1.0, b)))


def market():
    """正規ボラ63点を満期順、同一満期内ではストライクの昇順に生成する。"""
    y = SHIFT[None, :] * BP
    _, u = cu(y, BETA[:, None])
    a, r, e = (A0[:, None], CORR[:, None], ETA[:, None])
    d = (np.arcsinh((r + e * u / a) / np.sqrt(1 - r * r)) - np.arctanh(r)) / e
    return np.divide(y, d, out=np.broadcast_to(a, d.shape).copy(), where=y != 0).ravel() / BP


def starting_point():
    """基準市場で事前に求めた初期値を規格化する。全ケース共通。"""
    a = np.array([60.636, 62.455, 64.205, 65.876, 67.462, 68.953, 70.339, 71.6, 72.651]) * BP
    r = np.array([-0.3111, -0.2896, -0.2656, -0.2415, -0.2174, -0.1934, -0.1695, -0.1455, -0.1213])
    v = np.array([0.1804, 0.184, 0.1874, 0.1908, 0.1942, 0.1975, 0.2009, 0.2042, 0.2073])
    return (np.column_stack([a, r, v]) / SCALE).ravel()


def curve(z):
    """年次割引因子と [規格化係数27, ゼロレート10] に関する微分を返す。"""
    p = np.r_[1.0, np.exp(-BP * T * z)]
    dp = np.vstack((np.zeros(37), -(BP * T * p[1:])[:, None] * E37[27:]))
    return (p, dp)


def one_step(j, aa, rr, nn):
    """j は0始まり。シフト前の割引行列と当該区間の3枚の導関数を作る。"""
    x = grid
    a, r, nu = np.array([aa, rr, nn]) * SCALE
    c, u = cu(np.clip(x, -B, B), BETA[j])
    v = c * c * ((nu * u + r * a) ** 2 + (1 - r * r) * a * a)
    dv = 2 * c * c * np.array([a + r * nu * u, a * nu * u, r * a * u + nu * u * u]) * SCALE[:, None]
    muh = -KAPPA[j] * x * h
    d = abs(muh)
    active = v < 3 * d
    z = np.divide(v, 3 * d, out=np.zeros_like(v), where=active)
    # extra は補正後の分散率から |ドリフト| × h を引いた値。
    extra = np.where(active, d * z * z * (3 - z), v - d)
    slope = np.where(active, z * (2 - z), 1.0)
    up = (extra + 2 * np.maximum(muh, 0)) / (2 * N * h * h)
    down = (extra + 2 * np.maximum(-muh, 0)) / (2 * N * h * h)
    stay = 1 - up - down
    if not np.isfinite(up + down + stay).all():
        raise ArithmeticError('Non-finite probabilities')
    if min(up.min(), down.min(), stay.min()) < 0:
        raise ArithmeticError('invalid transition')

    def tri(pu, p0, pd):
        tri = np.diag(p0) + np.diag(pu[:-1], 1) + np.diag(pd[1:], -1)
        tri[0, 0] += pd[0]
        tri[-1, -1] += pu[-1]
        return tri
    P = tri(up, stay, down)
    if np.max(abs(P.sum(axis=1) - 1)) > 5e-15:
        raise ArithmeticError('row sum')
    disc = np.exp(-x[:, None] / N)
    dP = np.array([tri(w, -2 * w, w) for w in slope * dv / (2 * N * h * h)])
    return (disc * P, disc * dP)


@lru_cache(maxsize=32)
def layer(j, aa, rr, nn):
    """1年分を二乗で集約する。市場設定や格子の変更時はキャッシュを破棄する。"""
    W, dW = one_step(j, aa, rr, nn)
    for k in range(N.bit_length() - 1):
        dW = dW @ W + W @ dW
        W = W @ W
    return (W, dW)


def build(theta, z):
    """年次の状態価格、支払日までの割引債と年金現価、および37列の微分。"""
    P, dP = curve(z)
    state = np.zeros((11, M))
    state[0, L] = 1.0
    ds = np.zeros((11, M, 37))
    layers = []
    for i, j in enumerate(YEAR):
        W, dW = layer(int(j), *theta.reshape(9, 3)[j])
        idx = slice(3 * j, 3 * j + 3)
        y = W.T @ state[i]
        dy = W.T @ ds[i]
        dy[:, idx] += (state[i] @ dW).T
        c = P[i + 1] / y.sum()
        dc = (dP[i + 1] - c * dy.sum(axis=0)) / y.sum()
        state[i + 1] = c * y
        ds[i + 1] = c * dy + y[:, None] * dc
        layers.append((W, dW, idx, c, dc))
    if np.max(abs(state.sum(axis=1) - P)) > 2e-12:
        raise ArithmeticError('curve fit')
    bond, ann = (np.ones_like(state), np.zeros_like(state))
    db, da = (np.zeros_like(ds), np.zeros_like(ds))
    for i in range(9, 0, -1):
        W, dW, idx, c, dc = layers[i]
        for value, tangent, flow in [(bond, db, 0.0), (ann, da, 1.0)]:
            vec = value[i + 1] + flow
            tmp = W @ vec
            value[i] = c * tmp
            tangent[i] = c * (W @ tangent[i + 1]) + tmp[:, None] * dc
            tangent[i, :, idx] += c * (dW @ vec).T
    return (P, dP, state, ds, layers, bond, db, ann, da)


def implied(p, offset, t):
    """年金現価で除したペイヤー価格からBachelierの年率ボラとベガを求める。"""

    def fun(s):
        if s == 0:
            return max(-offset, 0.0) - p
        d = -offset / s
        return s * np.exp(-0.5 * d * d) / PI2 - offset * ndtr(d) - p
    if fun(0.0) >= 0 or fun(0.5) <= 0:
        raise ValueError('IV')
    sd = brentq(fun, 0.0, 0.5, xtol=1e-16)
    return (sd / np.sqrt(t), np.sqrt(t) * np.exp(-0.5 * (offset / sd) ** 2) / PI2)


def smiles(ctx):
    """欧州型の K-F を固定してボラ、37列のヤコビ行列、価格を求める。"""
    P, dP, state, ds, _, bond, db, ann, da = ctx
    f, jac, prices = ([], [], [])
    for i in range(1, 10):
        A, dA = (P[i + 1:].sum(), dP[i + 1:].sum(axis=0))
        F = (P[i] - P[10]) / A
        dF = (dP[i] - dP[10] - F * dA) / A
        for m in SHIFT * BP:
            K = F + m
            U = 1 - bond[i] - K * ann[i]
            exercised = U > 0
            price = state[i] @ np.maximum(U, 0.0)
            dprice = np.maximum(U, 0.0) @ ds[i] - (state[i] * exercised) @ (db[i] + K * da[i] + ann[i, :, None] * dF)
            iv, vega = implied(price / A, m, i)
            f.append(iv / BP)
            jac.append((dprice - price / A * dA) / (A * vega * BP))
            prices.append(price)
    return (np.array(f), np.array(jac), np.array(prices))


def fit(x0, z, q):
    """値とヤコビ行列を同じ試行点で共有し、制約付き最小二乗問題を解く。"""
    saved = [None, None]

    def pair(x):
        if not np.array_equal(x, saved[0]):
            f, G, _ = smiles(build(x, z))
            saved[:] = [x.copy(), (f - q, G[:, :27])]
        return saved[1]
    sol = least_squares(
        lambda x: pair(x)[0], x0.copy(), jac=lambda x: pair(x)[1],
        bounds=BOUNDS, method='trf', max_nfev=30,
        ftol=2e-12, xtol=2e-12, gtol=2e-12,
    )
    if not sol.success:
        raise RuntimeError(sol.message)
    return (sol.x, sol.nfev)


def implicit(x, z, q, step=0.0001):
    """有効制約を除き、残差の曲率項を含めた H, R, J と自由変数の添字を返す。"""
    f, G, _ = smiles(build(x, z))
    J, r = (G[:, :27], f - q)
    gradient = J.T @ r
    lo = x - BOUNDS[0] < 1e-08
    hi = BOUNDS[1] - x < 1e-08
    free = np.flatnonzero(~(lo | hi))
    if (np.any(gradient[lo] <= 1e-7) or np.any(gradient[hi] >= -1e-7)
            or len(free) == 0 or np.max(abs(gradient[free])) > 1e-5):
        raise ValueError('stationarity')
    if np.min(np.minimum(x - BOUNDS[0], BOUNDS[1] - x)[free]) <= step:
        raise ValueError('bounds')
    J = J[:, free]
    # 自由変数ごとに残差の二階項を1行ずつ加える。
    HR = J.T @ G
    for ip, p in enumerate(free):
        d = np.zeros_like(x)
        d[p] = step
        top = smiles(build(x + d, z))[1]
        bot = smiles(build(x - d, z))[1]
        HR[ip] += r @ ((top - bot) / (2 * step))
    H = HR[:, free]
    H = (H + H.T) / 2
    eig = np.linalg.eigvalsh(H)
    if eig[0] <= 0 or eig[-1] / eig[0] > 10000000000.0:
        raise ValueError('Hessian')
    return (H, HR[:, 27:], J, free)


def risk(g, sys):
    """全取引の勾配を右辺に並べ、市場ボラ63列と金利10列に変換する。"""
    H, R, J, free = sys
    lam = np.linalg.solve(H, g[free])
    return np.vstack([J @ lam, g[27:] - R.T @ lam]).T


def bermudan(ctx, K, side):
    """全取引の支払日が共通のときの対照計算。出力の価格単位は元本bp。"""
    P, dP, state, ds, layers, bond, db, ann, da = ctx
    v = np.zeros((M, len(K)))
    saved = {}
    for i in range(9, -1, -1):
        W, dW, idx, c, dc = layers[i]
        u = W @ v
        cont = c * u
        if i:
            exercise = side * (1 - bond[i, :, None] - ann[i, :, None] * K)
            mask = exercise > cont
            cur = np.where(mask, exercise, cont)
        else:
            mask = np.zeros_like(cont, dtype=bool)
            cur = cont
        saved[i] = (mask, u, v)
        v = cur
    price = v[L] / BP
    bar = np.zeros_like(v)
    bar[L] = 1.0
    g = np.zeros((37, len(K)))
    for i in range(10):
        W, dW, idx, c, dc = layers[i]
        mask, u, vnext = saved[i]
        bc = bar * ~mask
        if i:
            e = bar * mask * side
            g -= db[i].T @ e + da[i].T @ e * K
        g += dc[:, None] * np.sum(bc * u, axis=0)
        for k in range(3):
            g[idx.start + k] += c * np.sum(bc * (dW[k] @ vnext), axis=0)
        bar = c * (W.T @ bc)
    return (price, g / BP)


def calibrate():
    """市場ごとに1回呼ぶ。キャッシュ消去とデータ準備は計時対象外。"""
    layer.cache_clear()
    q = market()
    x0 = starting_point()
    t = clock()
    x, n = fit(x0, Z0, q)
    a = clock()
    ctx = build(x, Z0)
    f, _, _ = smiles(ctx)
    sys = implicit(x, Z0, q)
    b = clock()
    diag = dict(nfev=n, calibration=a - t, prep=b - a, rmse=np.sqrt(np.mean((f - q) ** 2)))
    return (x, ctx, sys, diag)


def original(ctx, sys):
    k = F0 + BP * np.tile(np.linspace(-100.0, 100.0, 500), 2)
    s = np.repeat([1.0, -1.0], 500)
    t = clock()
    v, g = bermudan(ctx, k, s)
    r = risk(g, sys)
    return (v, g, r, clock() - t)
```

</details>

<details>
<summary><code>events.py</code>　個別日程の一括評価と逆伝播</summary>

```python
# file: events.py
"""異なる行使日と支払日を持つ取引の一括評価。日付は1年を512分割した整数。"""
import market as m
import numpy as np
from dataclasses import dataclass
from collections import defaultdict
from scipy.sparse import csr_matrix
from time import perf_counter as clock
N, M, BP = (m.N, m.M, m.BP)


@dataclass(frozen=True)
class Trade:
    """dates は初回行使日と後続の支払日。exercise は最終日を除く各日の行使可否。"""
    dates: tuple
    exercise: tuple
    k: float
    side: float


def portfolios(seed=714):
    """同じ乱数列を使って対応する取引の日程をずらす。金利 k は小数。"""
    rng = np.random.default_rng(seed)
    out = {k: [] for k in ['original', 'annual', 'aligned', 'staggered', 'adjusted', 'quarterly']}
    terms = rng.choice(np.arange(2 * N + 2, 10 * N + 1, 2), size=1000, replace=False)
    freq = rng.choice([1, 2, 4], 1000, p=[0.25, 0.5, 0.25])
    call_freq = np.minimum(freq, rng.choice([1, 2, 4], 1000, p=[0.45, 0.35, 0.2]))
    offsets = rng.uniform(-0.01, 0.01, size=1000)
    sides = rng.permutation(np.repeat([1.0, -1.0], 500))
    ks = m.F0 + BP * np.tile(np.linspace(-100.0, 100.0, 500), 2)
    for i, T in enumerate(terms):
        T = int(T)
        out['original'].append(Trade(tuple(range(N, 10 * N + 1, N)), (True,) * 9, float(ks[i]), 1.0 if i < 500 else -1.0))
        mat = (T + N - 1) // N
        s = float(sides[i])
        out['annual'].append(Trade(tuple(range(N, mat * N + 1, N)), (True,) * (mat - 1), float(m.F0 + offsets[i]), s))
        Tq = (T + 127) // 128 * 128
        shift = Tq - T
        for name in ['aligned', 'staggered', 'adjusted', 'quarterly']:
            fr = 4 if name == 'quarterly' else int(freq[i])
            gap = 1 if name == 'quarterly' else fr // int(call_freq[i])
            p = N // fr
            periods = (Tq - 384) // p
            dates = np.arange(Tq - periods * p, Tq + 1, p)
            if name != 'aligned':
                dates -= shift
            if name in ['adjusted', 'quarterly']:
                dates[1:-1] += 2 * rng.integers(-2, 3, size=periods - 1)
            ex = tuple((i % gap == 0 for i in range(periods)))
            k = float(fr * np.expm1(0.02 / fr) + offsets[i])
            assert len(dates) == len(ex) + 1 and np.all(np.diff(dates) > 0) and (dates[0] > 0)
            out[name].append(Trade(tuple(map(int, dates)), ex, k, s))
    return out


def stats(trades):
    return dict(
        trades=len(trades),
        terms=len({a.dates[-1] for a in trades}),
        schedules=len({(a.dates, a.exercise) for a in trades}),
        coupon_dates=len({t for a in trades for t in a.dates[1:]}),
        exercise_dates=len({t for a in trades for t, b in zip(a.dates, a.exercise) if b}),
        total_dates=len({t for a in trades for t in a.dates}),
        exercises=sum((sum(a.exercise) for a in trades)),
        payments=sum((len(a.dates) - 1 for a in trades)),
    )


def plan(trades):
    """年境界で分け、各区間を2のべきに分解する。0は行使・支払いがない印。"""
    if not trades:
        raise ValueError("Empty portfolio")
    groups = defaultdict(list)
    first = np.empty(len(trades), int)
    side = np.array([t.side for t in trades])
    all_times = set()
    for l, a in enumerate(trades):
        if (len(a.dates) < 2 or len(a.exercise) != len(a.dates) - 1
                or not a.exercise[0] or not (0 < a.dates[0] < a.dates[-1] <= 10 * N)
                or any(type(t) is not int for t in a.dates)
                or any(u <= t for t, u in zip(a.dates, a.dates[1:]))
                or a.side not in (-1, 1) or not np.isfinite(a.k)):
            raise ValueError('Invalid swaption schedule or terms')
        first[l] = a.dates[0]
        all_times.update(a.dates)
        oldyear, rank = -1, 0
        for t, u, call in zip(a.dates, a.dates[1:], a.exercise):
            cash = (1.0 if u == a.dates[-1] else 0.0) + a.k * (u - t) / N
            s = t
            while s < u:
                y = s // N
                rank = 0 if oldyear != y else rank + 1
                oldyear = y
                stop = min(u, (y + 1) * N)
                rem = stop - s
                while rem:
                    # 最下位の1ビットを取り出す。分割点に新たな支払いは置かない。
                    step = rem & -rem
                    k = step.bit_length() - 1
                    on_call = s if s == t and call else 0
                    on_pay = u if s + step == u else 0
                    groups[y, rank, k].append((l, on_call, on_pay, cash if on_pay else 0.0))
                    s += step
                    rem -= step
    rows = []
    for (y, rank, k), recs in sorted(groups.items()):
        a, b, c, d = zip(*recs)
        rows.append((min(y, 8), k, np.array(a), np.array(b), np.array(c), np.array(d)))
    return (first, side, sorted(all_times), rows)


def powers(x, ctx=None):
    """各係数区間の1, 2, 4, ..., 512ステップの行列とその係数微分を返す。"""
    bank = {}
    for j in range(9):
        W, D = m.one_step(j, *x.reshape(9, 3)[j])
        bank[j, 0] = (W, D)
        for k in range(1, 10):
            if k == 9 and ctx is not None:
                W, D = ctx[4][j][:2]
            else:
                D, W = (D @ W + W @ D, W @ W)
            bank[j, k] = (W, D)
    return bank


def shifts(z, bank, compiled):
    """全イベントで H, dH を保存し、初回行使日だけシフト前状態価格と係数微分を保持。"""
    first, side, times, rows = compiled
    entries = np.unique(first)
    idx = {int(t): j for j, t in enumerate(entries)}
    lookup = np.array([idx[int(t)] for t in first])
    st = np.zeros((len(entries), M, 28))
    H = np.zeros(10 * N + 1)
    dH = np.zeros((10 * N + 1, 37))
    target, _ = m.curve(z)
    e = np.zeros((M, 28))
    e[m.L, 0] = 1.0
    stride = int(np.gcd.reduce(times + [N]))
    k = stride.bit_length() - 1
    required = set(times)
    # e の先頭列が状態価格、残りの27列が規格化係数による微分。
    for y in range(10):
        j = min(y, 8)
        W, dW = bank[j, k]
        cols = slice(1 + 3 * j, 4 + 3 * j)
        if stride <= 8:
            A = csr_matrix(W.T)
            D = csr_matrix(np.vstack([p.T for p in dW]))
        for tick in range(y * N + stride, (y + 1) * N + 1, stride):
            if stride <= 8:
                tmp = A @ e
                tmp[:, cols] += (D @ e[:, 0]).reshape(3, M).T
            else:
                tmp = W.T @ e
                tmp[:, cols] += (e[:, 0] @ dW).T
            e = tmp
            if tick not in required:
                continue
            if tick in idx:
                st[idx[tick]] = e
            f = (tick - y * N) / N
            p = target[y] ** (1 - f) * target[y + 1] ** f
            mass = e.sum(axis=0)
            H[tick] = p / mass[0]
            dH[tick, :27] = -H[tick] * mass[1:] / mass[0]
            if y:
                dH[tick, 26 + y] = -BP * (1 - f) * y * H[tick]
            dH[tick, 27 + y] = -BP * f * (y + 1) * H[tick]
    return (H, dH, st, lookup)


def price_grad(bank, compiled, shift):
    """価値を後退計算し、保存した入力と行使マスクを使って勾配を時刻順に伝播する。"""
    H, dH, st, lookup = shift
    first, side, times, rows = compiled
    n = len(side)
    X = np.zeros((n, 2, M))
    tape = []
    # X の第2軸は順にオプションと利付債。取引は行に置く。
    for j, k, ix, call, pay, amt in reversed(rows):
        W = bank[j, k][0]
        v = X[ix]
        v[:, 1, :] += (H[pay] * amt)[:, None]
        u = (v.reshape(-1, M) @ W.T).reshape(v.shape)
        mask = None
        if np.any(call):
            ex = side[ix, None] * (H[call, None] - u[:, 1, :])
            mask = (call[:, None] > 0) & (ex > u[:, 0, :])
            u[:, 0, :] = np.where(mask, ex, u[:, 0, :])
        X[ix] = u
        tape.append((v, mask))
    grad = np.zeros((n, 37))
    price = np.empty(n)
    bar = np.zeros_like(X)
    for left in range(0, n, 64):
        ids = slice(left, left + 64)
        tmp = st[lookup[ids]]
        vals = np.einsum('im,imp->ip', X[ids, 0, :], tmp)
        price[ids] = vals[:, 0]
        grad[ids, :27] = vals[:, 1:]
        bar[ids, 0, :] = tmp[:, :, 0]
    # 初回行使日から満期に向けて随伴変数を送る。
    for j, k, ix, call, pay, amt in rows:
        v, mask = tape.pop()
        W, D = bank[j, k]
        b = bar[ix]
        if mask is not None:
            ex = b[:, 0, :] * mask * side[ix, None]
            b[:, 1, :] -= ex
            b[:, 0, :] *= ~mask
            grad[ix] += ex.sum(axis=1)[:, None] * dH[call]
        gg = grad[ix, 3 * j:3 * j + 3]
        for l in range(3):
            u = (v.reshape(-1, M) @ D[l].T).reshape(v.shape)
            gg[:, l] += np.einsum('itm,itm->i', b, u)
        grad[ix, 3 * j:3 * j + 3] = gg
        b = (b.reshape(-1, M) @ W).reshape(v.shape)
        if np.any(pay):
            grad[ix] += (amt * b[:, 1, :].sum(axis=1))[:, None] * dH[pay]
        bar[ix] = b
    return (price / BP, grad.T / BP)


def run_books(trades, x, z, ctx, sys):
    """校正後に一つのポートフォリオを計算する。x, z, ctx, sys は同じ市場で揃える。"""
    start = clock()
    compiled = plan(trades)
    a = clock()
    stride = int(np.gcd.reduce(compiled[2] + [N]))
    if stride == N:
        bank = {(j, 9): ctx[4][j][:2] for j in range(9)}
    else:
        bank = powers(x, ctx)
    b = clock()
    shift = shifts(z, bank, compiled)
    c = clock()
    v, g = price_grad(bank, compiled, shift)
    d = clock()
    r = m.risk(g, sys)
    stop = clock()
    timing = dict(
        plan=a - start,
        powers=b - a,
        curve=c - b,
        portfolio=d - c,
        solve=stop - d,
        increment=stop - start,
        layers=len(compiled[-1]),
        chunks=sum((len(row[2]) for row in compiled[-1])),
    )
    return (v, g, r, timing)
```

</details>

<details>
<summary><code>bench.py</code>　7ケースのベンチマーク</summary>

```python
# file: bench.py
"""同じ市場で日程だけを変えた場合を含む7ケースの計測。"""
import market as m
import events as e
from pathlib import Path
import numpy as np
import json, csv, sys, platform, scipy
import argparse


def calc(d, num=5):
    """最初の1回を除外し、順序を交替しながら計測する。各ケースの初回出力も残す。"""
    if num < 1:
        raise ValueError("Repeat count must be positive")
    d.mkdir(exist_ok=True, parents=True)
    books = e.portfolios()
    desc = {name: e.stats(b) for name, b in books.items()}
    desc['control'] = desc['original']
    (d / 'books.json').write_text(json.dumps(desc, indent=2))
    with (d / 'calendar.csv').open('w', newline='') as fp:
        w = csv.writer(fp)
        w.writerow(['book', 'id', 'K', 'side', 'dates_in_512ths', 'exercise_before_last_date'])
        for name, b in books.items():
            for l, x in enumerate(b):
                w.writerow([name, l + 1, x.k, x.side,
                            ' '.join(map(str, x.dates)),
                            ''.join(str(int(a)) for a in x.exercise)])
    means = {}
    data = []
    with (d / 'times.csv').open('w', newline='') as fp:
        writer = None
        names = ['control', *books.keys()]
        for run in range(num + 1):
            x, ctx, sys1, ds = m.calibrate()
            np.testing.assert_allclose(ds['rmse'], 0.01753244604849039, rtol=1e-08)
            order = names.copy()
            if run % 2 == 0:
                order = order[::-1]
            roll = run % len(order)
            order = order[roll:] + order[:roll]
            for name in order:
                if name == 'control':
                    v, g, r, tm = m.original(ctx, sys1)
                    base = (v, g, r)
                    dt = dict(
                        plan=0.0,
                        powers=0.0,
                        curve=0.0,
                        portfolio=tm,
                        solve=0.0,
                        increment=tm,
                        layers=10,
                        chunks=10000,
                    )
                else:
                    v, g, r, dt = e.run_books(books[name], x, m.Z0, ctx, sys1)
                    if name == 'original':
                        check = (v, g, r)
                assert np.isfinite(v).all() and np.isfinite(r).all() and (r.shape == (1000, 73))
                if run == 1:
                    np.savez_compressed(d / (name + '.npz'), x=x, pv=v, risk=r)
                row = dict(
                    rep=run,
                    name=name, **ds, **dt,
                    total=ds['calibration'] + ds['prep'] + dt['increment'],
                )
                print(run, name, 'incr', round(row['increment'], 4), 'total', round(row['total'], 4), flush=True)
                if run == 0:
                    continue
                if writer is None:
                    writer = csv.DictWriter(fp, fieldnames=list(row.keys()))
                    writer.writeheader()
                writer.writerow(row)
                fp.flush()
                data.append(row)
            for lhs, rhs in zip(base, check):
                np.testing.assert_allclose(lhs, rhs, rtol=1e-08, atol=2e-08)
            np.testing.assert_allclose(
                [base[0][249], base[2][249, :63].sum(), base[2][249, 63:].sum()],
                [334.46674608689926, 5.859785126532851, 3.2045900074633322],
                atol=5e-9, rtol=1e-9,
            )
    for name in names:
        rows = [r for r in data if r['name'] == name]
        meds = {key: float(np.median([r[key] for r in rows])) for key in rows[0] if key not in ['name', 'rep']}
        for key in ('increment', 'total'):
            values = [r[key] for r in rows]
            meds[key + '_min'] = min(values)
            meds[key + '_max'] = max(values)
        means[name] = meds
        print(name, 'median seconds', meds['increment'], meds['total'])
    with (d / 'median.csv').open('w', newline='') as fp:
        writer = csv.DictWriter(fp, fieldnames=['book'] + list(means[names[0]].keys()))
        writer.writeheader()
        for name, vals in means.items():
            writer.writerow(dict(book=name, **vals))
    env = dict(python=sys.version, numpy=np.__version__, scipy=scipy.__version__,
               arch=platform.machine(), threads=1)
    (d / 'environment.json').write_text(json.dumps(env, indent=2))


if __name__ == '__main__':
    p = argparse.ArgumentParser()
    p.add_argument('--out', default='results')
    p.add_argument('--repeat', type=int, default=5)
    args = p.parse_args()
    calc(Path(args.out), args.repeat)
```

</details>

<details>
<summary><code>verify.py</code>　逐次計算と再校正による検算</summary>

```python
# file: verify.py
"""三対角行列を1ステップずつ適用する価格検算と、3方向の上下再校正。"""
import market as m
import events as e
import numpy as np
import json, argparse
from pathlib import Path
from scipy.sparse import csr_matrix
N, M, BP = (m.N, m.M, m.BP)


def reference(trades, x, z):
    """単一ステップの割引で割引債、年金現価、オプションを別々に後退計算する。"""
    shifts = np.zeros(10 * N)
    p, _ = m.curve(z)
    state = np.zeros(M)
    state[m.L] = 1
    W = []
    for y, j in enumerate(m.YEAR):
        A = csr_matrix(m.one_step(j, *x[3 * j:3 * j + 3])[0])
        W.append(A)
        B = A.T.tocsr()
        for i in range(1, N + 1):
            v = B @ state
            t = i / N
            shifts[y * N + i - 1] = p[y] ** (1 - t) * p[y + 1] ** t / v.sum()
            state = v * shifts[y * N + i - 1]
    n = len(trades)
    full = np.zeros((M, 3 * n))
    maturity = {}
    flow = {}
    ex = {}
    for l, a in enumerate(trades):
        maturity.setdefault(a.dates[-1], []).append(l)
        for t, u, b in zip(a.dates, a.dates[1:], a.exercise):
            flow.setdefault(u, []).append((l, (u - t) / N))
            if b:
                ex.setdefault(t, []).append((l, a.side, a.k))
    for t in reversed(range(10 * N)):
        for l in maturity.get(t + 1, []):
            full[:, l] = 1.0
        for l, a in flow.get(t + 1, []):
            full[:, n + l] += a
        full = shifts[t] * (W[t // N] @ full)
        for l, s, k in ex.get(t, []):
            full[:, 2 * n + l] = np.maximum(full[:, 2 * n + l], s * (1.0 - full[:, l] - k * full[:, n + l]))
    return full[m.L, 2 * n:] / BP


def prices_masks(p, x, z):
    """バンプした係数と曲線で価値と行使判断だけを取り直す。"""
    banks = e.powers(x)
    H, _, tau, lookup = e.shifts(z, banks, p)
    first, side, _, rows = p
    val = np.zeros((len(first), 2, M))
    flags = []
    # X の第2軸は順にオプションと利付債。取引は行に置く。
    for j, k, ix, call, pay, amt in reversed(rows):
        W = banks[j, k][0]
        v = val[ix]
        v[:, 1, :] += (H[pay] * amt)[:, None]
        u = (v.reshape(-1, M) @ W.T).reshape(v.shape)
        if np.any(call):
            ex = side[ix, None] * (H[call, None] - u[:, 1, :])
            mask = (call[:, None] > 0) & (ex > u[:, 0, :])
            u[:, 0, :] = np.where(mask, ex, u[:, 0, :])
            flags.append((ix, mask))
        val[ix] = u
    return (np.einsum('im,im->i', val[:, 0], tau[lookup, :, 0]) / BP, flags)


def verify(root):
    """取引別の価格と、行使判断を区別した市場感応度を照合する。"""
    books = e.portfolios()
    check = {}
    for case in ['aligned', 'staggered', 'adjusted', 'quarterly']:
        a = np.load(root / (case + '.npz'))
        ids = np.array([0, 1, 7, 57, 103, 149, 205, 321, 500, 523, 671, 727, 805, 889, 900, 999])
        ref = reference([books[case][k] for k in ids], a['x'], m.Z0)
        worst = float(abs(ref - a['pv'][ids]).max())
        assert worst < 1e-07
        check[case + '_max_price_bp'] = worst
        print(case, worst, flush=True)
    ctrl = np.load(root / 'control.npz')
    general = np.load(root / 'original.npz')
    for key in ['pv', 'risk']:
        check['matched_max_' + key] = float(abs(ctrl[key] - general[key]).max())
    market = m.market()
    d = np.load(root / 'adjusted.npz')
    x = d['x']
    p = e.plan(books['adjusted'])
    base, mask0 = prices_masks(p, x, m.Z0)
    np.testing.assert_allclose(base, d['pv'], atol=1e-09, rtol=1e-10)
    width = 0.001
    for direction in [31, 63, 72]:
        vv = []
        stable = np.ones(len(base), bool)
        stat = []
        for sign in [-1, 1]:
            q = market.copy()
            z = m.Z0.copy()
            if direction < 63:
                q[direction] += sign * width
            else:
                z[direction - 63] += sign * width
            xb, n = m.fit(x, z, q)
            f, G, _ = m.smiles(m.build(xb, z))
            assert ((xb > m.BOUNDS[0] + 1e-06) & (xb < m.BOUNDS[1] - 1e-06)).all()
            stat.append(float(np.max(abs(G[:, :27].T @ (f - q)))))
            price, ms = prices_masks(p, xb, z)
            vv.append(price)
            for (ix, a), (_, b) in zip(mask0, ms):
                stable[ix] &= np.all(a == b, axis=1)
        fd = (vv[1] - vv[0]) / (2 * width)
        err = abs(fd - d['risk'][:, direction])
        row = dict(
            width=width,
            n_switched=int(sum(~stable)),
            max_abs=float(np.max(err)),
            max_stable=float(np.max(err[stable])),
            median=float(np.median(err)),
            max_stationarity=max(stat),
        )
        print(direction + 1, row, flush=True)
        check['direction_' + str(direction + 1)] = row
        assert row['max_stable'] < 0.002 and max(stat) < 1e-05
    (root / 'checks.json').write_text(json.dumps(check, indent=2))


if __name__ == '__main__':
    p = argparse.ArgumentParser()
    p.add_argument('--root', default='results')
    verify(Path(p.parse_args().root))
```

</details>
