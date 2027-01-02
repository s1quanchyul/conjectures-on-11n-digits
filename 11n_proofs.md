# \(11^n\) 十进制截断族：证明

本文是《\(11^n\) 十进制截断族：猜想与结果》的证明部分。定理、命题的编号及所用记号与该文一致。本文公式编号一律带前缀 \(P\)；引用该文公式时写明“该文 (x.y)”。以下始终令
\[
\alpha\in\mathbb R,\qquad L_n=\lfloor n\alpha\rfloor+1,
\]
但在第 3 节中 \(\alpha\) 是积分变量，在第 4–6 节中 \(\alpha\) 是固定参数；每次使用时都会重新说明。记 \(e(x)=e^{2\pi ix}\)。

---

## 1. 预备引理

### 1.1 偏差与 Weyl 判别法

对 \([0,1)\) 上的概率测度 \(\mu\)，记
\[
D(\mu)=\sup_{I\subset[0,1)\text{ 为区间}}|\mu(I)-|I||.
\]
Fourier 系数记为 \(\widehat\mu(h)=\int_0^1e(hx)\,d\mu(x)\)。Weyl 判别法断言：\(\mu_j\Rightarrow\mathrm{Leb}\) 当且仅当对每个 \(h\ne0\)，\(\widehat\mu_j(h)\to0\)。

**引理 1.1（Erdős–Turán）.** 对任意概率测度 \(\mu\) 和整数 \(H\ge1\)，
\[
D(\mu)\le\frac1{H+1}+\sum_{h=1}^H\frac{|\widehat\mu(h)|}{h}.
\tag{P1.1}
\]
这是 Erdős–Turán 不等式的常数 1 形式。若 \(\mu=\frac1M\sum_{n=1}^M\delta_{x_n}\)，则
\[
\widehat\mu(h)=\frac1M\sum_{n=1}^M e(hx_n).
\]

### 1.2 振荡积分

**引理 1.2（van der Corput）.** 设 \(J\subset\mathbb R\) 为有限区间，\(F\in C^r(J)\) 为实函数，\(\Lambda>0\)。

1. 若 \(r\ge2\) 且 \(|F^{(r)}(x)|\ge\Lambda\) 对所有 \(x\in J\) 成立，则
   \[
   \left|\int_Je^{iF(x)}\,dx\right|\le A_r\Lambda^{-1/r}.
   \tag{P1.2}
   \]
2. 若 \(r=1\)、\(F'\) 在 \(J\) 上单调且 \(|F'(x)|\ge\Lambda\)，则
   \[
   \left|\int_Je^{iF(x)}\,dx\right|\le K_1\Lambda^{-1}.
   \tag{P1.3}
   \]
常数只与 \(r\) 有关。应用到 \(e(F)=e^{2\pi iF}\) 时只需把 \(F\) 换成 \(2\pi F\)，常数仍为绝对常数。\(r\ge2\) 的情形不需要单调性；\(r=1\) 的单调性条件不可省。标准证明可参见 Graham–Kolesnik 的专著。

### 1.3 指数多项式的零点数

**引理 1.3.** 设 \(\mu_1,\dots,\mu_m\) 是互不相同的实数，\(b_1,\dots,b_m\) 是不全为零的复数。则函数
\[
G(x)=\sum_{j=1}^m b_je^{\mu_jx}
\]
在 \(\mathbb R\) 上至多有 \(m-1\) 个不同实零点。

*证明.* 不妨设 \(\mu_1<\cdots<\mu_m\)。对 \(m\) 归纳。\(m=1\) 时 \(G(x)=b_1e^{\mu_1x}\) 无零点。设结论对 \(m-1\) 成立，并假设 \(G\) 有至少 \(m\) 个不同实零点。令
\[
H(x):=e^{-\mu_1x}G(x)=b_1+\sum_{j=2}^m b_je^{(\mu_j-\mu_1)x}.
\]
则 \(H\) 与 \(G\) 有相同的零点。由 Rolle 定理，\(H'\) 在 \(H\) 的相邻零点之间各有一个零点，因而至少有 \(m-1\) 个不同实零点。但 \(H'\) 是 \(m-1\) 个互异实指数 \(\mu_j-\mu_1\)（\(j=2,\dots,m\)）的非零指数多项式，其系数 \(b_j(\mu_j-\mu_1)\ne0\)。由归纳假设，\(H'\) 至多有 \(m-2\) 个实零点，矛盾。故 \(G\) 至多有 \(m-1\) 个实零点。若某个 \(\mu_j=0\)，仍把 \(0\) 视为指数；证明逐字适用。\(\square\)

### 1.4 差分不等式

**引理 1.4（差分不等式）.** 设 \(I\subset\mathbb Z\) 是至多含 \(2R\) 个整数的连续区间，\(R\ge1\)，\(z_t\in\mathbb C\) 且 \(|z_t|\le1\)。取正整数 \(s,H\) 使 \(sH\le R\)。把 \(z_t\) 在 \(I\) 外补为零。则
\[
\left|\frac1R\sum_{t\in I}z_t\right|^2
\le\frac6H+6\max_{1\le h\le H}
\left|\frac1R\sum_{t\in I\cap(I-hs)}z_{t+hs}\overline{z_t}\right|.
\tag{P1.4}
\]

*证明.* 记 \(S_0=\sum_{t\in I}z_t\)，
\[
S_h=\sum_{t\in I\cap(I-hs)}z_{t+hs}\overline{z_t},
\qquad
M=\max_{1\le h\le H}|S_h|.
\]
对每个整数 \(u\)，令
\[
y_u=\sum_{h=0}^H z_{u-hs}\mathbf 1_I(u-hs).
\]
则
\[
\sum_{u\in\mathbb Z}y_u=(H+1)S_0.
\]
非零的 \(y_u\) 只出现在 \(I\cup(I+s)\cup\cdots\cup(I+Hs)\) 中，而该并集是长度至多
\[
|I|+Hs\le 2R+R=3R
\]
的区间，故最多含 \(3R\) 个整数。由 Cauchy–Schwarz，
\[
(H+1)^2|S_0|^2
=\left|\sum_u y_u\right|^2
\le 3R\sum_u|y_u|^2.
\]
另一方面，展开 \(|y_u|^2\) 并按位移差合并，得
\[
\sum_u|y_u|^2
=(H+1)|I|+\sum_{d=1}^H(H+1-d)S_d
\]
（取实部；若写成复数的实部，下面的绝对值估计仍成立）。于是
\[
\sum_u|y_u|^2
\le(H+1)|I|+H\sum_{d=1}^H|S_d|
\le 2R(H+1)+H^2M.
\]
代入并除以 \((H+1)^2R^2\)，利用 \(H\ge1\)，
\[
\left|\frac{S_0}{R}\right|^2
\le \frac{6R(H+1)}{(H+1)^2R^2}
+\frac{3H^2M}{(H+1)^2R^2}
\le\frac6H+3\frac{M}{R}
\le\frac6H+6\frac{M}{R}.
\]
证毕。\(\square\)

### 1.5 Grönwall 型递归

下面反复使用一个初等递归：若 \(H_j\ge2\)、\(F_0\le C_0R^{-1/6}\)（或在底侧为 \(C_0R^{-1/4}\)）且
\[
F_j^2\le\frac6{H_j}+6F_{j-1},
\]
则选择 \(C\ge\max\{C_0,1\}\) 使 \(C^2\ge12+6C\)，并利用
\[
\frac1{H_j}\le2R^{-1/(10\cdot2^j)}
\]
可得
\[
F_j\le C R^{-1/(20\cdot2^j)}.
\tag{P1.5}
\]
这是简单归纳：把 \(F_{j-1}\le C R^{-1/(10\cdot2^j)}\) 代入，右端至多
\[
12R^{-1/(10\cdot2^j)}+6C R^{-1/(10\cdot2^j)}
\le C^2R^{-1/(10\cdot2^j)}.
\]

---

## 2. 定理 1 的证明

本节固定 \(f:\mathbb N\to\mathbb Z_{\ge0}\)，并对 \(\alpha\in[0,1)\) 积分。记
\[
H_{k,h}(x):=e\!\left(h10^{k-1+\{x\}}\right)\qquad(h\in\mathbb Z\setminus\{0\},\ k\ge0).
\]
则 \(H_{k,h}\) 是 1-周期函数，且
\[
H_{k,h}(n\alpha)=e\!\left(h10^{k-1+\{n\alpha\}}\right)=e(hX_n(f)).
\]
令
\[
c_{k,h}(r):=\int_0^1H_{k,h}(x)e(-rx)\,dx,
\qquad \mu_{k,h}:=c_{k,h}(0).
\]

### 2.1 Fourier 系数的统一衰减

**引理 2.1.** 存在绝对常数 \(C\)，使得对所有 \(h\ne0\)、\(k\ge0\)、\(r\in\mathbb Z\)，令 \(T=|h|10^{k-1}\)，则
\[
|c_{k,h}(r)|\le C
\begin{cases}
T^{-1},&r=0,\\[1mm]
T^{-1/2},&r\ne0,\\[1mm]
|r|^{-1},&|r|\ge20\ln10\,T.
\end{cases}
\tag{P2.1}
\]
并且对每个整数 \(a\ge1\)，
\[
\sum_{r\ne0}|c_{k,h}(ar)|^2\le \frac{K_1}{a},
\tag{P2.2}
\]
其中 \(K_1\) 是与 \(h,k,a\) 无关的绝对常数。

*证明.* 负 \(h\) 的情形由共轭得到，故设 \(h\ge1\)。对 \(r=0\)，作代换 \(u=10^x\)，得
\[
c_{k,h}(0)=\frac1{\ln10}\int_1^{10}e(h10^{k-1}u)\frac{du}{u}.
\]
由一阶导数的分部积分估计，\(|c_{k,h}(0)|\le C/T\)（当 \(T\) 有界时用平凡界吸收）。

对一般的 \(r\)，相位 \(\phi(x)=h10^{k-1+x}-rx\) 满足
\[
|\phi''(x)|=2\pi h(\ln10)^2 10^{k-1+x}\asymp T.
\]
二阶导数检验给出 \(|c_{k,h}(r)|\le C T^{-1/2}\)（当 \(T\le1\) 时由平凡界 \(|c|\le1\) 吸收）。最后，若 \(|r|\ge20\ln10\,T\)，则
\[
|\phi'(x)|=2\pi\left|h(\ln10)10^{k-1+x}-r\right|\ge \pi |r|
\]
对所有 \(x\in[0,1]\) 成立；且 \(\phi'\) 单调。一次分部积分给出 \(|c_{k,h}(r)|\le C/|r|\)。

下面证明 (P2.2)。若 \(|ar|\ge20\ln10\,T\)，用第三行；否则用第二行。记 \(C_0=20\ln10\)。将 \(r\ne0\) 分成
\[
|r|\le\frac{C_0T}{a}
\qquad\text{与}\qquad
|r|>\frac{C_0T}{a}.
\]
第一部分至多有 \(2C_0T/a\) 项，每项 \(|c_{k,h}(ar)|\le CT^{-1/2}\)，平方后总和至多
\[
\frac{2C_0T}{a}\cdot\frac{C^2}{T}=\frac{2C_0C^2}{a}.
\]
第二部分用 \(|c_{k,h}(ar)|\le C/(a|r|)\)，故总和至多
\[
\sum_{|r|>C_0T/a}\frac{C^2}{a^2r^2}
\ll\frac1{a^2}\min\left(1,\frac{a}{C_0T}\right).
\]
若 \(C_0T\ge1\)，此式 \(\le C/(aC_0T)\le C/a\)；若 \(C_0T<1\)，此式 \(\le C/a^2\le C/a\)。合并得 (P2.2)。\(\square\)

### 2.2 Gram 矩阵的总和控制

定义
\[
Z_{n,h}(\alpha):=H_{f(n),h}(n\alpha)-\mu_{f(n),h}.
\]
由 Fourier 展开，
\[
H_{f(n),h}(n\alpha)=\sum_{r\in\mathbb Z}c_{f(n),h}(r)e(rn\alpha),
\]
故
\[
Z_{n,h}(\alpha)=\sum_{r\ne0}c_{f(n),h}(r)e(rn\alpha).
\tag{P2.3}
\]
记
\[
C_{n,m}:=\langle Z_{n,h},Z_{m,h}\rangle
=\int_0^1Z_{n,h}(\alpha)\overline{Z_{m,h}(\alpha)}\,d\alpha.
\]

**引理 2.2.** 对任意 \(n,m\ge1\)，令 \(d=\gcd(n,m)\)，则
\[
|C_{n,m}|\le K_2\frac{d}{\sqrt{nm}},
\tag{P2.4}
\]
其中 \(K_2\) 与 \(n,m,h\) 无关。并且
\[
\sum_{n,m\le N}|C_{n,m}|
\le K_3N\ln(2N).
\tag{P2.5}
\]

*证明.* 令 \(n=du\)、\(m=dv\)，则 \((u,v)=1\)。由 (P2.3) 及 Fourier 正交性，
\[
C_{n,m}
=\sum_{\substack{r,s\ne0\\rn=sm}}
c_{f(n),h}(r)\overline{c_{f(m),h}(s)}.
\]
方程 \(rn=sm\) 等价于 \(rdu=sdv\)，即 \(ru=sv\)。由 \((u,v)=1\)，存在 \(\ell\in\mathbb Z\setminus\{0\}\) 使 \(r=v\ell\)、\(s=u\ell\)。故
\[
C_{n,m}=\sum_{\ell\ne0}c_{f(n),h}(v\ell)\overline{c_{f(m),h}(u\ell)}.
\]
Cauchy–Schwarz 与 (P2.2) 给出
\[
|C_{n,m}|
\le\left(\sum_{\ell\ne0}|c_{f(n),h}(v\ell)|^2\right)^{1/2}
\left(\sum_{\ell\ne0}|c_{f(m),h}(u\ell)|^2\right)^{1/2}
\le\frac{K_1}{\sqrt{uv}}
=K_1\frac{d}{\sqrt{nm}}.
\]
为证 (P2.5)，按 \(d\le N\) 分组，去掉 \(u,v\) 互素的限制只会增大上界：
\[
\sum_{n,m\le N}|C_{n,m}|
\le K_1\sum_{d\le N}\sum_{u,v\le N/d}\frac1{\sqrt{uv}}
\le K_1\sum_{d\le N}\left(\sum_{u\le N/d}\frac1{\sqrt u}\right)^2.
\]
因 \(\sum_{u\le X}u^{-1/2}\le2\sqrt X\)，上式
\[
\le4K_1\sum_{d\le N}\frac Nd
\le K_3N\ln(2N).
\]
证毕。\(\square\)

注意：由 (P2.5) 只能得到 Gram 矩阵元素的绝对和，不能得到无限矩阵的统一算子范数界；下文正是利用这个绝对和来控制最大函数。

### 2.3 最大函数

令
\[
S_{M,h}(\alpha):=\sum_{n\le M}Z_{n,h}(\alpha).
\]
**引理 2.3.** 对每个 \(\varepsilon>0\)，存在几乎处处的集合 \(G_\varepsilon\subset[0,1)\)，使得对所有 \(\alpha\in G_\varepsilon\) 及所有充分大的 \(N\)，
\[
\max_{M\le N}|S_{M,h}(\alpha)|
\ll_{\alpha,f,\varepsilon,h}\sqrt N\,\ln^{3+\varepsilon}(2N).
\tag{P2.6}
\]
更强的、关于 \(h\le N\) 统一的估计是
\[
\int_0^1\max_{M\le N}|S_{M,h}(\alpha)|^2\,d\alpha
\ll N\ln^3(2N),
\tag{P2.7}
\]
常数与 \(h\) 无关；并且
\[
W_N(\alpha):=\sum_{h=1}^N\frac1h\max_{M\le N}|S_{M,h}(\alpha)|
\tag{P2.8}
\]
满足
\[
\|W_N\|_2^2\ll N\ln^5(2N).
\tag{P2.9}
\]

*证明.* 先取 \(N=2^j\)。任一前缀 \([1,M]\)（\(M\le N\)）可写成至多 \(j+1\) 个不相交二进制区间的并。因此
\[
\max_{M\le N}|S_{M,h}|
\le\sum_{r=0}^j\max_{Q\in\mathcal D_{j,r}}\left|\sum_{n\in Q}Z_{n,h}\right|,
\]
其中 \(\mathcal D_{j,r}\) 是 \([1,N]\) 中长度为 \(2^r\) 的二进制区间族。对固定 \(r\)，各 \(Q\in\mathcal D_{j,r}\) 不交，故
\[
\int_0^1\max_{Q\in\mathcal D_{j,r}}\left|\sum_{n\in Q}Z_{n,h}\right|^2d\alpha
\le\sum_{Q\in\mathcal D_{j,r}}\left\|\sum_{n\in Q}Z_{n,h}\right\|_2^2.
\]
展开每个平方，利用 (P2.5)（先对全部 \(n,m\le N\) 求和，再限制到 \(n,m\in Q\)），得
\[
\sum_{Q\in\mathcal D_{j,r}}\left\|\sum_{n\in Q}Z_{n,h}\right\|_2^2
\le\sum_{n,m\le N}|C_{n,m}|
\ll N\ln(2N).
\]
对 \(r=0,\dots,j\) 求和并用 Cauchy–Schwarz，得到
\[
\int_0^1\max_{M\le N}|S_{M,h}|^2\,d\alpha
\ll(j+1)^2N\ln(2N)
\ll N\ln^3(2N).
\]
对一般 \(N\) 取 \(2^{J-1}<N\le2^J\)，由单调性得到同样的界 (P2.7)。

由 Minkowski 不等式，
\[
\|W_N\|_2
\le\sum_{h=1}^N\frac1h\left\|\max_{M\le N}|S_{M,h}|\right\|_2
\ll\sqrt{N\ln^3(2N)}\sum_{h=1}^N\frac1h
\ll\sqrt{N\ln^5(2N)}.
\]
故 (P2.9) 成立。

现在固定 \(\varepsilon>0\)，取二进 \(N=2^j\) 及
\[
t_N:=\sqrt N\,\ln^{3+\varepsilon}(2N).
\]
由 Chebyshev 不等式与 (P2.9)，
\[
\mathbb P\{W_N>t_N\}\ll \frac{N\ln^5(2N)}{N\ln^{6+2\varepsilon}(2N)}
\ll\frac1{\ln^{1+2\varepsilon}(2N)}.
\]
关于 \(j\) 可和。由 Borel–Cantelli，存在满测集 \(G_\varepsilon\)，使对每个 \(\alpha\in G_\varepsilon\)，所有充分大的二进 \(N\) 满足
\[
W_N(\alpha)\le C_{\alpha,f,\varepsilon}\sqrt N\,\ln^{3+\varepsilon}(2N).
\]
对一般 \(M\) 取二进 \(N\) 使 \(N/2<M\le N\)，由 \(W_M\le W_N\)，有
\[
W_M(\alpha)\le C'_{\alpha,f,\varepsilon}\sqrt M\,\ln^{3+\varepsilon}(2M).
\]
又对固定 \(h\ge1\)，当 \(N\ge h\) 时
\[
\max_{M\le N}|S_{M,h}(\alpha)|\le h\,W_N(\alpha),
\]
故结合一般 \(M\) 的取法即得 (P2.6)。\(\square\)

### 2.4 从指数和到偏差

**引理 2.4.** 对每个 \(\varepsilon>0\) 及几乎处处的 \(\alpha\)，
\[
D_N(f,\alpha)
\ll_{\alpha,f,\varepsilon}
\frac{\ln^{3+\varepsilon}(2N)}{\sqrt N}
+\frac1N\sum_{n=1}^N10^{-f(n)}.
\tag{P2.10}
\]

*证明.* 取 \(H=N\) 的 Erdős–Turán 不等式 (P1.1)。经验测度 \(\mu_N=N^{-1}\sum_{n\le N}\delta_{X_n(f)}\) 的 Fourier 系数为
\[
\widehat\mu_N(h)=\frac1N\sum_{n\le N}H_{f(n),h}(n\alpha)
=\frac1N S_{N,h}(\alpha)+\frac1N\sum_{n\le N}\mu_{f(n),h}.
\]
于是
\[
D_N(f,\alpha)
\le\frac1{N+1}
+\frac1N\sum_{h=1}^N\frac1h\max_{M\le N}|S_{M,h}(\alpha)|
+\frac1N\sum_{n=1}^N\sum_{h=1}^N\frac{|\mu_{f(n),h}|}{h}.
\]
第一项和中间项由 (P2.6) 控制为 \(C\ln^{3+\varepsilon}(2N)/\sqrt N\)。对均值项，由 (P2.1) 的 \(r=0\) 估计，
\[
|\mu_{k,h}|=|c_{k,h}(0)|\ll\frac1{h10^{k-1}}=\frac{10^{1-k}}{h}.
\]
因此
\[
\sum_{h=1}^N\frac{|\mu_{f(n),h}|}{h}
\ll10^{-f(n)}\sum_{h=1}^N\frac1{h^2}
\ll10^{-f(n)}.
\]
代回即得 (P2.10)。\(\square\)

由 (P2.10) 立即得到该文偏差界 (3.3) 的充分性部分。

再验证该文的密度条件 (3.1) 与 (3.2) 等价。若 (3.1) 成立，固定 \(\varepsilon>0\)，取 \(K\) 使 \(10^{-K}<\varepsilon/2\)。则
\[
\frac1N\sum_{n\le N}10^{-f(n)}
\le\frac1N\sum_{\substack{n\le N\\f(n)\le K}}1
+10^{-K}
\le\frac{\#\{n\le N:f(n)\le K\}}N+\frac{\varepsilon}{2}
<\varepsilon
\]
对充分大 \(N\) 成立，故 (3.2) 成立。反之，若 (3.2) 成立且 \(K\ge0\)，则
\[
\frac{\#\{n\le N:f(n)\le K\}}N
\le10^K\frac1N\sum_{n\le N}10^{-f(n)}\longrightarrow0,
\]
故 (3.1) 成立。于是 (P2.10) 与该文密度条件 (3.1) 一起给出该文偏差界 (3.3)，充分性得证。

下面证明必要性。

### 2.5 有限层的极限平均严格小于 \(1/2\)

对 \(k\ge0\)，令
\[
b_k:=\int_0^1\left\{10^{k-1+x}\right\}\,dx.
\tag{P2.11}
\]
注意对固定 \(n\)，映射 \(\alpha\mapsto\{n\alpha\}\) 保持 \([0,1)\) 上的 Lebesgue 测度，因此
\[
\int_0^1X_n(f,\alpha)\,d\alpha=b_{f(n)}.
\tag{P2.12}
\]

**引理 2.5.** 对每个 \(k\ge0\)，有 \(b_k<1/2\)；且当 \(k=0\) 时
\[
b_0=\frac{9}{10\ln10}=\frac{0.9}{\ln10}< \frac12,
\tag{P2.13}
\]
而当 \(k\ge1\) 时（记 \(A=10^{k-1}\)），随机变量 \(\{10^{k-1+x}\}\)（\(x\) 均匀）的密度为
\[
p_k(y)=\frac1{\ln10}\sum_{j=A}^{10A-1}\frac1{j+y},\qquad 0<y<1,
\tag{P2.14}
\]
它严格递减，故 \(b_k<1/2\)。

*证明.* \(k=0\) 直接计算：
\[
b_0=\int_0^1 10^{x-1}dx=\frac{10-1}{10\ln10}=\frac{9}{10\ln10}.
\]
\(k\ge1\) 时，令 \(z=10^{k-1+x}\)，则 \(z\in[A,10A)\)，并且
\[
\frac{dz}{z\ln10}=dx.
\]
给定 \(y\in(0,1)\)，原像为 \(z=j+y\)，\(j=A,A+1,\dots,10A-1\)，故密度确为 (P2.14)。由于每个 \(1/(j+y)\) 关于 \(y\) 严格递减，\(p_k\) 严格递减，从而
\[
b_k-\frac12
=\int_0^{1/2}\left(y-\frac12\right)\bigl(p_k(y)-p_k(1-y)\bigr)\,dy<0.
\]
证毕。\(\square\)

此外，由 Riemann 和估计，
\[
\left|b_k-\frac12\right|\ll10^{-k}.
\tag{P2.15}
\]
事实上，对固定 \(y\in[0,1)\)，函数 \(x\mapsto1/(x+y)\) 单调，故
\[
\sum_{j=A}^{10A-1}\frac1{j+y}
=\ln\frac{10A+y}{A+y}+O(A^{-1}),
\]
而 \(p_k(y)=\frac1{\ln10}\bigl(\ln10+O(A^{-1})\bigr)=1+O(A^{-1})\)，且误差关于 \(y\) 一致；积分即得 (P2.15)。（下文只需要 \(b_k<1/2\) 与 \(b_k\to1/2\)，但 (P2.15) 也用于第 6 节。）

### 2.6 必要性：从中心化收敛集到零测例外集

设该文密度条件 (3.1) 失败。则存在固定 \(K\ge0\) 与 \(\eta>0\)，以及一列 \(M_i\to\infty\)，使
\[
\#\{n\le M_i:f(n)\le K\}\ge\eta M_i.
\tag{P2.16}
\]
令
\[
\delta_K:=\min_{0\le k\le K}\left(\frac12-b_k\right)>0.
\]
由 \(b_k\le1/2\) 对所有 \(k\) 成立及 (P2.16)，
\[
\frac1{M_i}\sum_{n\le M_i}b_{f(n)}
\le\eta\left(\frac12-\delta_K\right)+(1-\eta)\frac12
=\frac12-\eta\delta_K.
\tag{P2.17}
\]

现在取由引理 2.3 的 Borel–Cantelli 论证得到的满测集 \(G\)：对每个 \(\alpha\in G\) 和每个固定 \(h\ne0\)，
\[
\frac1M\sum_{n\le M}Z_{n,h}(\alpha)\longrightarrow0.
\tag{P2.18}
\]
这里对可数多个 \(h\) 取交集即可。设 \(\alpha\in G\)，并假设 \(X_n(f,\alpha)\) 均匀分布。由 Weyl 判别法，对每个 \(h\ne0\)，
\[
\frac1M\sum_{n\le M}e(hX_n(f,\alpha))\longrightarrow0.
\]
因为 \(e(hX_n(f,\alpha))=Z_{n,h}(\alpha)+\mu_{f(n),h}\)，与 (P2.18) 相减得到**确定性结论**
\[
\frac1M\sum_{n\le M}\mu_{f(n),h}\longrightarrow0
\qquad(h\ne0).
\tag{P2.19}
\]
注意这不是关于 \(\alpha\) 的积分，而是对固定的 \(\alpha\in G\) 成立。

定义对 \(\alpha\) 平均后的经验测度
\[
\overline\nu_M:=\frac1M\sum_{n=1}^M\int_0^1\delta_{X_n(f,\alpha)}\,d\alpha.
\]
由 (P2.19)，其非零 Fourier 系数为
\[
\widehat{\overline\nu}_M(h)
=\frac1M\sum_{n=1}^M\int_0^1e(hX_n(f,\alpha))\,d\alpha
=\frac1M\sum_{n=1}^M\mu_{f(n),h}\longrightarrow0.
\]
故由 Weyl 判别法，\(\overline\nu_M\Rightarrow\mathrm{Leb}\)。函数 \(y\mapsto y\) 在 \([0,1)\) 上有界，且只在 \(0\) 不连续，而 Lebesgue 测度无原子，所以
\[
\int_0^1y\,d\overline\nu_M(y)\longrightarrow\frac12.
\]
另一方面，由 (P2.12)，
\[
\int_0^1y\,d\overline\nu_M(y)
=\frac1M\sum_{n=1}^M b_{f(n)}.
\]
因此
\[
\frac1M\sum_{n=1}^M b_{f(n)}\longrightarrow\frac12,
\]
与 (P2.17) 沿子列 \(M_i\) 的矛盾。故 \(G\) 中没有任何 \(\alpha\) 使 \(X_n(f,\alpha)\) 均匀分布；均匀集包含于 \(G^c\)，而 \(G^c\) 为零测集。必要性得证。

结合引理 2.4 与上述必要性，定理 1 全部证毕。\(\square\)

---

## 3. 定理 2 的证明

定理 2 的证明分成五步：先对有限张候选表证明一个统一的高阶矩估计，再由 Borel–Cantelli 得到同时偏差，然后把幂次族与线性族的不可数参数化归为有限候选表，处理 B1 的层平均，最后得到分段常值窗口的结构推论。

### 3.1 有限候选表引理

**引理 3.1.** 固定正整数 \(A\) 与 \(\varepsilon>0\)。对每个充分大的二进数 \(M=2^j\)，设 \(\mathcal C_M\) 是至多 \(O(M^A)\) 个候选 \((I,\mathbf k)\) 的集合，其中 \(I\subset[M,2M)\) 是非空整数区间，\(\mathbf k=(k_n)_{n\in I}\) 是整数表，且
\[
k_n\ge(\ln M)^2\qquad(n\in I).
\tag{P3.1}
\]
则存在满测集 \(\Omega\subset[0,1)\)（依赖候选族与 \(\varepsilon\)），使得对每个 \(\alpha\in\Omega\)，所有充分大的二进 \(M\) 同时满足：对每个 \((I,\mathbf k)\in\mathcal C_M\) 及每个 \(1\le h\le M\)，
\[
\left|\sum_{n\in I}e\!\left(h10^{k_n-1+\{n\alpha\}}\right)\right|
\le M^{\varepsilon/2}|I|^{1/2},
\tag{P3.2}
\]
并且
\[
D_I\!\left(\{10^{k_n-1+\{n\alpha\}}\}_{n\in I}\right)
\ll_{A,\varepsilon}M^\varepsilon|I|^{-1/2}.
\tag{P3.3}
\]
这里的常数与起始尺度可以依赖候选表族；在 (P3.2) 中它们对 \(h\) 一致。

证明显然分成高阶矩与并集两步。

### 3.2 高阶矩核心

**引理 3.2.** 固定正整数 \(p\)。存在 \(M_0(p)\)，使对一切二进 \(M\ge M_0(p)\)、任意非空区间 \(I\subset[M,2M)\)、任意整数表 \(\mathbf k\) 满足 (P3.1) 及任意 \(h\ge1\)，
\[
\int_0^1\left|\sum_{n\in I}e\!\left(h10^{k_n-1+\{n\alpha\}}\right)\right|^{2p}d\alpha
\ll_p |I|^p.
\tag{P3.4}
\]

*证明.* 记 \(S_h(\alpha)=\sum_{n\in I}e(h10^{k_n-1+\{n\alpha\}})\)。展开 \(|S_h|^{2p}\)：
\[
|S_h(\alpha)|^{2p}
=\sum_{\mathbf n,\mathbf m\in I^p}
e\!\left(h\sum_{i=1}^p\left(10^{k_{n_i}-1+\{n_i\alpha\}}
       -10^{k_{m_i}-1+\{m_i\alpha\}}\right)\right).
\]
将多重集 \(\{\!\{n_1,\dots,n_p\}\!\}\) 与 \(\{\!\{m_1,\dots,m_p\}\!\}\) 相同的项称为对角项。固定左边有序 \(p\)-元组后，右边至多有 \(p!\) 个排列，故对角项总数至多 \(p!|I|^p\)，其积分绝对值总和为 \(O_p(|I|^p)\)。

对其余非对角项，消去两边共同出现的指标。每一项化为
\[
\int_0^1e(F(\alpha))\,d\alpha,\qquad
F(\alpha)=h\sum_{i=1}^s a_i10^{k_{n_i}-1+\{n_i\alpha\}},
\tag{P3.5}
\]
其中 \(n_1,\dots,n_s\) 互不相同，\(a_i\in\mathbb Z\setminus\{0\}\)，\(|a_i|\le p\)，且
\[
\sum_{i=1}^s a_i=0.
\]
因而 \(2\le s\le2p\)。这样的项至多有 \((2M)^{2p}\) 个。

下面固定一组 \(n_i,a_i\)，估计 (P3.5) 中的积分。记
\[
T:=10^{(\ln M)^2-1}.
\]
在任意不含点 \(n_i\alpha\in\mathbb Z\)（\(1\le i\le s\)）的开区间上，令
\[
Y_i(\alpha):=a_ih10^{k_{n_i}-1+\{n_i\alpha\}}.
\]
则
\[
|Y_i(\alpha)|\ge T,\qquad
Y_i'(\alpha)=\lambda_iY_i(\alpha),\qquad
\lambda_i:=n_i\ln10,
\]
且 \(\lambda_i\) 两两不同，并满足 \(\lambda_i\ge M\ln10\)，\(|\lambda_i-\lambda_j|\ge\ln10\)。

令 \(D=d/d\alpha\)。直接计算得到
\[
\prod_{i=2}^s(D-\lambda_i)F'
=\lambda_1Y_1\prod_{i=2}^s(\lambda_1-\lambda_i).
\tag{P3.6}
\]
事实上，\(F'=\sum_{j=1}^s\lambda_jY_j\)；当算子 \(\prod_{i=2}^s(D-\lambda_i)\) 作用于第 \(j\ge2\) 项时，因子 \(D-\lambda_j\) 使其为零，只有 \(j=1\) 项留下。右端绝对值至少
\[
c_pMT.
\]
左端是 \(F',F'',\dots,F^{(s)}\) 的线性组合，各系数绝对值之和至多
\[
\prod_{i=2}^s(1+\lambda_i)\le C_pM^{s-1}.
\]
故在每个点都有
\[
\max_{1\le r\le s}|F^{(r)}(\alpha)|
\ge c'_pT M^{2-s}
\ge c''_pT M^{2-2p}.
\tag{P3.7}
\]
取与 \(M\) 无关的常数 \(c_p\in(0,c''_p]\)，令
\[
\Lambda:=c_pT M^{2-2p}.
\tag{P3.8}
\]
由于
\[
\log_{10}\Lambda=(\ln M)^2-1+(2-2p)\log_{10}M+O(1)\longrightarrow+\infty,
\]
存在 \(M_0(p)\)，使 \(M\ge M_0(p)\) 时 \(\Lambda\ge1\)。

现在用以下点切割 \([0,1)\)：

- 所有 \(n_i\alpha\in\mathbb Z\) 的点；
- 对 \(1\le r\le s\)、\(\sigma\in\{\pm1\}\)，所有满足 \(F^{(r)}(\alpha)=\sigma\Lambda\) 的点；
- 所有满足 \(F''(\alpha)=0\) 的点。

由引理 1.3，\(F^{(r)}-\sigma\Lambda\) 与 \(F''\) 都只有 \(O_p(1)\) 个实零点；而前一类点共 \(O_p(M)\) 个。故 \([0,1)\) 被切成 \(O_p(M)\) 个开区间。在每个开区间内：

1. 由 (P3.7)，存在一个固定的 \(r\in\{1,\dots,s\}\)，使 \(|F^{(r)}|\ge\Lambda\) 在整个区间上成立（因各方程 \(F^{(r)}=\pm\Lambda\) 的零点都已被切开）；
2. \(F''\) 不变号，故 \(F'\) 单调。当 \(r=1\) 时，这正提供引理 1.2 所需的单调性。

由引理 1.2，每个开区间上的积分绝对值至多
\[
C_p\Lambda^{-1/r}\le C_p\Lambda^{-1/(2p)}.
\]
这里用了 \(r\le s\le2p\) 与 \(\Lambda\ge1\)。因此每个非对角项的积分绝对值至多
\[
C_pM\Lambda^{-1/(2p)}
=C_pM\,T^{-1/(2p)}M^{-(2-2p)/(2p)}
=C_pT^{-1/(2p)}M^{2-1/p}.
\tag{P3.9}
\]
因为 \(\ln T=(\ln M)^2-\ln10\)，对任意固定 \(B>0\)，只要 \(M\) 充分大（依赖 \(p,B\)），就有
\[
T^{-1/(2p)}M^{2-1/p}\le M^{-B}.
\tag{P3.10}
\]
取 \(B>2p+1\)，所有非对角项的总贡献至多
\[
O_p(M^{2p})\cdot O_{p,B}(M^{-B})=o(1).
\]
连同对角项的 \(O_p(|I|^p)\)，得到 (P3.4)（把 \(o(1)\) 吸收进 \(|I|^p\ge1\)）。\(\square\)

### 3.3 从高阶矩到有限候选表

固定 \(\varepsilon>0\) 与 \(p>\frac{A+1}{\varepsilon}\)。对每个候选 \((I,\mathbf k)\in\mathcal C_M\) 与每个 \(1\le h\le M\)，由引理 3.2 与 Markov 不等式，
\[
\mathbb P\left\{
\left|\sum_{n\in I}e(h10^{k_n-1+\{n\alpha\}})\right|
>M^{\varepsilon/2}|I|^{1/2}
\right\}
\ll_p\frac{|I|^p}{M^{p\varepsilon}|I|^p}
\ll_pM^{-p\varepsilon}.
\]
对至多 \(C_AM^A\) 个候选和 \(M\) 个频率取并集，坏事件概率至多
\[
O_{A,p}(M^{A+1-p\varepsilon}).
\]
由 \(p>(A+1)/\varepsilon\)，该概率为 \(O(M^{-1})\)，关于二进 \(M\) 可和。由 Borel–Cantelli，存在满测集 \(\Omega\)，使每个 \(\alpha\in\Omega\) 对所有充分大的二进 \(M\)、所有候选及所有 \(1\le h\le M\) 满足 (P3.2)。

最后从 (P3.2) 推出 (P3.3)。对候选区间 \(I\)，取 \(H=|I|\) 的 Erdős–Turán 不等式 (P1.1)：
\[
D_I\le\frac1{|I|+1}
+\frac1{|I|}\sum_{h=1}^{|I|}\frac1h
\left|\sum_{n\in I}e(hX_n)\right|.
\]
若 \(|I|=1\)，由 (P3.2) 直接得 \(D_I\le1\le M^\varepsilon|I|^{-1/2}\)。若 \(|I|\ge2\)，用 (P3.2) 得
\[
D_I\ll\frac1{|I|}
+M^{\varepsilon/2}|I|^{-1/2}\sum_{h=1}^{|I|}\frac1h
\ll M^\varepsilon|I|^{-1/2}.
\]
证毕。\(\square\)

### 3.4 候选表的计数

再固定两个整数 \(B\ge1\)、\(C\in\mathbb Z\)。对二进 \(M\)，考虑以下三类候选：

1. **幂次全块表及其限制.** 对 \(0<\beta<1\)，\(k_n=\lfloor n^\beta\rfloor+C\)，\(n\in[M,2M)\)。固定 \(n\) 时，\(\lfloor n^\beta\rfloor\) 关于 \(\beta\) 至多有 \(n\) 个跳点；所有 \(n\) 合计至多 \(O(M^2)\) 个跳点。在这些跳点之间整张表不变，故不同全块表为 \(O(M^2)\) 张。再把每张全块表限制到所有非空子区间 \(I\subset[M,2M)\)；子区间有 \(O(M^2)\) 个，故这一类共有 \(O(M^4)\) 张候选表。
2. **线性全块表及其限制.** 对 \(0<\gamma\le B\)，\(k_n=\lfloor\gamma n\rfloor+C\)。固定 \(n\) 时至多有 \(Bn+1\) 个跳点，合计 \(O_B(M^2)\)，故全块表为 \(O_B(M^2)\) 张；再取所有子区间限制，共 \(O_B(M^4)\) 张。
3. **常值子段表.** 对所有非空整数区间 \(I\subset[M,2M)\) 及所有整数 \(k\in[(\ln M)^2,3M]\)，取 \(k_n\equiv k\)。区间数 \(O(M^2)\)，\(k\) 的个数 \(O(M)\)，合计 \(O(M^3)\)。

三类相加，候选表总数至多 \(O_B(M^4)\)。这里 \(A=4\)。只保留满足 (P3.1) 的表；对每个固定的正参数，充分大的 \(M\) 时对应的表自动被保留。对固定 \(B,C\)，把引理 3.1 给出的满测集记作 \(\Omega_{B,C,\varepsilon}\)。

### 3.5 量词交换与偏差

取可数交
\[
\Omega:=\bigcap_{B=1}^\infty\bigcap_{C\in\mathbb Z}\bigcap_{\ell=1}^\infty
\Omega_{B,C,1/\ell}.
\tag{P3.11}
\]
则 \(\Omega\) 仍为满测集。下面验证定理 2 的各项结论。固定任意 \(\varepsilon>0\)，取 \(\ell\ge1/\varepsilon\)；由于 \(M^{1/\ell}\le M^\varepsilon\)，以下在 \(\Omega_{B,C,1/\ell}\) 上使用引理 3.1 所得的界自动给出 \(\varepsilon\) 的界。

**幂次窗口.** 固定 \(0<\beta<1\) 与 \(C\)。取 \(B=1\)，并设 \(\alpha\in\Omega_{1,C,1/\ell}\)。对二进 \(M\)，全块表 \((I=[M,2M),k_n=\lfloor n^\beta\rfloor+C)\) 满足 (P3.1)（固定 \(\beta,C\) 后，充分大 \(M\) 时成立），故由 (P3.2)–(P3.3)，
\[
D_{[M,2M)}(f,\alpha)\ll M^{-1/2+\varepsilon}.
\]
把 \([1,N]\) 分成二进块及最后一个前缀块。前缀块包含在某个 \([M,2M)\) 中，故 (P3.3) 同样适用。按块长加权，每块的未归一化误差为 \(O(M^\varepsilon\sqrt{|I|})\)，几何求和得
\[
D_N(f,\alpha)\ll N^{-1/2+\varepsilon}.
\]
这正是该文 (3.4)。

**线性窗口.** 固定 \(0<\gamma<\infty\) 与 \(C\)。取整数 \(B\ge\gamma\)，并设 \(\alpha\in\Omega_{B,C,1/\ell}\)。对全块表 \(k_n=\lfloor\gamma n\rfloor+C\) 用同样的论证。表中同时包含所有 \(0<\gamma'\le B\)，故一次并集即覆盖该区间内的全部斜率；对 \(B\) 取可数交即覆盖所有固定 \(\gamma>0\)。偏差界同为 \(N^{-1/2+\varepsilon}\)。

**B1 层平均.** 固定 \(0<\beta<1\) 与 \(h\ne0\)。取 \(\alpha\in\Omega_{1,0,1/\ell}\)。对充分大的二进 \(M\) 及块 \(Q=[M,2M)\)（最后一个块取前缀），考虑
\[
I_{k,Q}:=\{n\in Q:f(n)=k\},\qquad
S_{k,Q}:=\sum_{n\in I_{k,Q}}e(hX_n).
\]
当 \(I_{k,Q}\ne\varnothing\) 且 \(k\ge(\ln M)^2\) 时，\(I_{k,Q}\) 上 \(f(n)\equiv k\) 是第 3 类常值候选。由 (P3.2)（对充分大 \(M\) 有 \(h\le M\)），
\[
|S_{k,Q}|\le M^{\varepsilon/2}|I_{k,Q}|^{1/2}.
\]
块内这种层至多有 \(f(2M)\le(2M)^\beta=O(M^\beta)\) 个，故
\[
\sum_k\frac{|S_{k,Q}|^2}{|I_{k,Q}|}
\le M^\varepsilon\cdot O(M^\beta)
\ll M^{\beta+\varepsilon}.
\tag{P3.12}
\]
对固定 \(\beta\)，当 \(M\) 充分大时，块 \(Q=[M,2M)\) 上恒有 \(f(n)\ge M^\beta\ge(\ln M)^2\)；有限多个初始块用平凡界 \(\sum_k|S_{k,Q}|^2/|I_{k,Q}|\le\sum_k|I_{k,Q}|\) 吸收，其总贡献为 \(O(1)\)。

把 \([1,N]\) 分成二进块 \(Q\)。对固定层 \(k\)，令 \(I_{k,N}=I_k\cap[1,N]\)，\(L_{k,N}=|I_{k,N}|\)，\(A_{k,N}(h)=L_{k,N}^{-1}\sum_{n\in I_{k,N}}e(hX_n)\)。由于各 \(I_{k,Q}\) 是 \(I_{k,N}\) 的一个分割，加权 Cauchy–Schwarz 给出
\[
L_{k,N}|A_{k,N}(h)|^2
=\frac{\left|\sum_QS_{k,Q}\right|^2}{\sum_Q|I_{k,Q}|}
\le\sum_Q\frac{|S_{k,Q}|^2}{|I_{k,Q}|}.
\]
对 \(k\) 与所有块求和，利用 (P3.12)，得
\[
\sum_kL_{k,N}|A_{k,N}(h)|^2
\ll\sum_{M\le N}M^{\beta+\varepsilon}
\ll N^{\beta+\varepsilon}.
\tag{P3.13}
\]
由于 \(\varepsilon>0\) 任意，(P3.13) 蕴含
\[
\sum_kL_{k,N}|A_{k,N}(h)|^2
\ll_{\alpha,\beta,h,\varepsilon}N^{\beta+2\varepsilon}.
\]
这就是该文 (3.6)。

最后证明定理 2(4)。固定 \(\delta>0\)，并取 \(\alpha\in\Omega\)；取 \(\varepsilon:=\delta/4\)，令 \(\ell\ge1/\varepsilon\)。考虑充分大的二进块 \(Q=[M,2M)\)（\(M=2^j\)）上的分段常值窗口，其常值段为 \(I_1,\dots,I_J\)，高度为 \(k_1,\dots,k_J\in[(\ln M)^2,3M]\)，且 \(J\le C_\delta M^{1-\delta}\)。每个 \(I_j\) 配上常值表 \(k_n\equiv k_j\) 都是第 3 类常值候选，故由引理 3.1（在 \(\alpha\in\Omega_{1,0,1/\ell}\) 上）有
\[
D_{I_j}\ll M^\varepsilon |I_j|^{-1/2}.
\]
于是对 \(Q\) 上任意区间 \(E\) 的计数误差至多
\[
\sum_j|I_j|D_{I_j}
\ll M^\varepsilon\sum_j|I_j|^{1/2}
\le M^\varepsilon\sqrt{J\sum_j|I_j|}
\le C_\delta M^{1-\delta/2+\varepsilon}.
\tag{P3.14}
\]
把各二进块（最后一块取前缀）的未归一化误差相加并除以总长度，得全局偏差至多
\[
\frac1N\sum_{M\le N}C_\delta M^{1-\delta/2+\varepsilon}
\ll N^{-\delta/2+\varepsilon}=N^{-\delta/4}\longrightarrow0.
\]
有限多个初始块的贡献为 \(O(1/N)\)。注意这里没有对可能的分段窗口族取并集：引理 3.1 同时控制了每一个常值段，而误差的绝对值可以按段相加。因此即使各块上的分段选择依赖已经看到的 \(\alpha\)，只要每块的段数满足上述限制，结论仍成立。定理 2 证毕。\(\square\)

---

## 4. 定理 3 的证明

本节复述所用条件。称 \(\alpha\) 满足有限型条件 (D)，若存在 \(\tau\ge1\)、\(c>0\) 使
\[
\|q\alpha\|\ge c\,q^{-\tau}\qquad(q\ge1).
\]
称非降整数函数 \(f\) 满足 (L)，若
\[
\log_2\ln n-\frac{(1+\tau)f(n)\ln10}{\ln n}\longrightarrow+\infty
\qquad\text{（记为 (L)）}.
\]
以下设 \(f\) 非降、\(f(n)\to\infty\)、最终可容许。先证明所需的实指数和估计，再把它接到分层后的旋转序列上。

### 4.1 实指数和估计

对充分大的 \(R\)，令
\[
H_j:=\left\lfloor R^{1/(10\cdot2^j)}\right\rfloor\quad(j\ge1),
\qquad
B_0:=R^{3/2},\qquad
B_j:=B_{j-1}\frac{R}{10H_j}\quad(j\ge1).
\tag{P4.1}
\]
对 \(j\ge0\)，定义
\[
F_j:=\sup_{\substack{R^{1/3}\le T\le B_j\\
I\subset[0,2R]\text{ 为至多 }2R\text{ 项的整数区间}}}
\left|\frac1R\sum_{t\in I}e\!\left(T10^{t/R}\right)\right|.
\tag{P4.2}
\]

**引理 4.1.** 设 \(R\) 充分大，\(J\ge1\) 且 \(2^J=o(\ln R)\)。则
\[
F_j\le C R^{-1/(20\cdot2^j)}\qquad(0\le j\le J),
\tag{P4.3}
\]
特别地 \(F_J\to0\)。此外，若 \(T_\star\ge1\)，则对 \(1\le T_\star\le T\le R^{1/3}\)，
\[
\left|\frac1R\sum_{t\in I}e\!\left(T10^{t/R}\right)\right|
\le C\left(\frac{1+T}{R}+\frac1T\right)
\le C\left(R^{-2/3}+T_\star^{-1}\right).
\tag{P4.4}
\]

*证明.* 先证 \(F_0\)。对 \(R^{1/3}\le T\le R^{3/2}=B_0\)，相位 \(f(t)=T10^{t/R}\) 满足 \(f''(t)\asymp T/R^2\)。二阶导数检验给出
\[
\left|\sum_{t\in I}e(f(t))\right|
\ll (b-a)\sqrt{\frac{T}{R^2}}+\sqrt{\frac{R^2}{T}}
\ll\sqrt T+\frac{R}{\sqrt T}
\]
（常数只依赖区间长度；首项也可用标准二阶导数和的估计直接得到）。因此
\[
\left|\frac1R\sum_{t\in I}e(T10^{t/R})\right|
\ll\frac{\sqrt T}R+\frac1{\sqrt T}
\le C R^{-1/6},
\tag{P4.5}
\]
因为 \(T\in[R^{1/3},R^{3/2}]\) 时两项的最大值分别在端点取得，且都不超过 \(R^{-1/6}\)。故 \(F_0\le C_0R^{-1/6}\)。

设 \(j\ge1\)，并取 \(B_{j-1}<T\le B_j\)。对 \(z_t=e(T10^{t/R})\) 使用差分不等式 (P1.4)，取 \(s=1,H=H_j\)。在 \(I\cap(I-h)\) 上，
\[
z_{t+h}\overline{z_t}
=e\!\left(T10^{t/R}(10^{h/R}-1)\right)
=e\!\left(T'10^{t/R}\right),
\]
其中
\[
T':=T(10^{h/R}-1).
\]
对充分大的 \(R\)，
\[
R^{1/3}\le (\ln10)\frac{T}{R}\le T'\le \frac{C H_jT}{R}\le B_{j-1}
\]
（中间用 \(T\ge R^{3/2}\)，右边用 \(T\le B_j=B_{j-1}R/(10H_j)\) 及 \(10^{H_j/R}-1\le C H_j/R\)，常数 \(C<10\)）。故这些相关项都被 \(F_{j-1}\) 控制，于是
\[
F_j^2\le\frac6{H_j}+6F_{j-1}.
\tag{P4.6}
\]
当 \(j\le J\) 时，由 \(2^J=o(\ln R)\) 及 \(R\) 充分大，有 \(10\cdot2^j\le\log_2R\)，故 \(H_j\ge2\)，并且
\[
\frac1{H_j}\le2R^{-1/(10\cdot2^j)}.
\]
由 §1.5 的递归即得 (P4.3)。

最后证明 (P4.4)。对 \(1\le T\le R^{1/3}\)，把和与积分比较；由 Euler 求和，差至多 \(O(1+\operatorname{Var}(e(f)))=O(1+T)\)。另一方面，\(f'(u)=T(\ln10)10^{u/R}\) 单调且绝对值至少 \(cT/R\)，由引理 1.2 的一阶导数形式，
\[
\left|\int_Ie(f(u))\,du\right|\ll\frac RT.
\]
除以 \(R\) 即得 (P4.4)。\(\square\)

### 4.2 把旋转拆成慢步长

固定正整数 \(u\)。先丢弃 \(n\le\sqrt N\)，因为其贡献为 \(O(\sqrt N/N)=o(1)\)。令
\[
f_N:=f(N)=O(\ln N\ln\ln N),
\tag{P4.7}
\]
其中用了 (L)。取
\[
Q:=\left\lfloor\frac{N^{1/(1+\tau)}}{(\ln N)^5}\right\rfloor.
\tag{P4.8}
\]
由 Dirichlet 逼近定理，存在 \(1\le q\le Q\) 使 \(\|q\alpha\|\le1/Q\)。记
\[
\delta:=\|q\alpha\|,\qquad R:=1/\delta.
\]
由 (D) 得 \(R\ge Q\) 且
\[
R\le c^{-1}Q^\tau,\qquad
qR\le c^{-1}Q^{1+\tau}.
\tag{P4.9}
\]
特别地，
\[
\ln R\ge\ln Q\ge\frac{\ln N}{1+\tau}-5\ln\ln N.
\tag{P4.10}
\]

现在把 \(\{n\alpha\}\) 在层 \(f(n)=k\) 内按模 \(q\) 的余数分组。一个层 \(I_k\) 是整数区间（\(f\) 非降）。对固定余数类，写 \(n_j=n_0+jq\)；则
\[
\{n_j\alpha\}=\{n_0\alpha\}+j\varepsilon\delta\pmod1,
\qquad \varepsilon=\pm1.
\]
必要时逆序读取，可设每次沿正向增加 \(1/R\)。每次越过 \(1\) 就切开；首尾各至多有一个短段，其余完整段的长度为 \(\lfloor R\rfloor\) 或 \(\lceil R\rceil\)，特别地至少为 \(R/2\)。每个短段长度小于 \(R\)，每层至多有 \(2q\) 个短段，故短段总长度至多 \(2qR\) 每层。所有层合计至多
\[
O\bigl((1+f_N)qR\bigr)
\tag{P4.11}
\]
个短段项。

在一个完整段上，相位可写成
\[
e\!\left(u10^{k-1+x}10^{t/R}\right),
\qquad 0\le x<1/R,\quad t=0,1,\dots,L-1,
\]
其中 \(L\asymp R\)，\(T=u10^{k-1+x}\)。为统一估计，记
\[
T_{\max}:=\max_{k\le f_N}u10^{k}\le u10^{f_N+1},
\qquad
T_{\min}:=u10^{f(\lfloor\sqrt N\rfloor)-1}\longrightarrow\infty.
\tag{P4.12}
\]
对 \(T\in[T_{\min},T_{\max}]\)：

- 若 \(T\le R^{1/3}\)，由 (P4.4)，归一化和为 \(O(R^{-2/3}+T_{\min}^{-1})=o(1)\)；
- 若 \(T\ge R^{1/3}\) 且 \(T_{\max}\le B_0\)，由 \(F_0\le C_0R^{-1/6}\) 直接得归一化和为 \(o(1)\)；
- 若 \(T\ge R^{1/3}\) 且 \(T_{\max}>B_0\)，取 \(J:=\lceil\log_R T_{\max}\rceil\ge1\)。由 (P4.10) 与 (L)，
  \[
  \log_2\ln R-\log_R T_{\max}
  \ge\log_2\ln N-\frac{(1+\tau)f_N\ln10}{\ln N}-O_\tau(1)
  \longrightarrow+\infty.
  \]
  故 \(\log_2\ln R-J\to+\infty\)，即 \(2^J=o(\ln R)\)。又 \(B_J\ge R^J\ge T_{\max}\)（由 \(H_i\ge1\) 及 \(J=o(\log R)\)），故由 (P4.3) 归一化和为 \(O(R^{-1/(20\cdot2^J)})=o(1)\)。

于是所有完整段上的归一化和一致为 \(o(1)\)。完整段总数至多 \(2N/R\)（因每段长度至少 \(R/2\)，完整段总长度不超过 \(N\)），故完整段的总贡献至多
\[
\frac{2N}{R}\cdot R\cdot o(1)=o(N).
\]
短段用平凡界 \(|z_t|\le1\)，贡献至多 (P4.11)。由 \(qR\le c^{-1}Q^{1+\tau}\) 及 \(f_N=O(\ln N\ln\ln N)\)，
\[
(1+f_N)qR
\ll\frac{f_NN}{(\ln N)^{5(1+\tau)}}
\ll\frac{N\ln\ln N}{(\ln N)^{5(1+\tau)-1}}
=o(N).
\]
因此对每个固定正整数 \(u\)，
\[
\left|\frac1N\sum_{n\le N}e(uX_n(f))\right|\longrightarrow0.
\]
负频率由共轭得到。对可数多个 \(u\) 取交集并用 Weyl 判别法，定理 3 得证。\(\square\)

---

## 5. 定理 4 的证明

本节设 \(g:\mathbb N\to\mathbb Z_{\ge0}\) 非降、\(g(n)\to\infty\)，\(f=L_n-g\) 最终可容许，并使用条件
\[
\log_2\ln n-\frac{g(n)\ln10}{\ln n}\longrightarrow+\infty
\qquad\text{（记为 (U)）}.
\]

### 5.1 模 \(2^a5^d\) 的整周期消去

**引理 5.1（LTE）.** 对整数 \(v\ge1\)，
\[
v_5(11^v-1)=1+v_5(v).
\tag{P5.1}
\]
若 \(v\) 为偶数，则
\[
v_2(11^v-1)=2+v_2(v);
\tag{P5.2}
\]
若 \(v\) 为奇数，则 \(v_2(11^v-1)=1\)。

*证明.* 对 \(p=5\)，由 LTE（\(5\nmid11\)），
\[
v_5(11^v-1)=v_5(11-1)+v_5(v)=1+v_5(v).
\]
对 \(p=2\)，当 \(v\) 为偶数时，
\[
v_2(11^v-1)=v_2(11-1)+v_2(11+1)+v_2(v)-1
=1+2+v_2(v)-1=2+v_2(v).
\]
当 \(v\) 为奇数时，\(11^v\equiv 11\equiv 3\pmod4\)，故 \(11^v-1\equiv 2\pmod4\)，即 \(v_2=1\)。\(\square\)

**引理 5.2（整周期消去）.** 设 \(m=2^a5^d>40\)、\((A,m)=1\)。则
\[
\sum_{t=0}^{m-1}e\!\left(\frac{A11^t}{m}\right)=0.
\tag{P5.3}
\]

*证明.* 先说明 \(e(A11^t/m)\) 以 \(m\) 为周期。由引理 5.1，
\[
v_2(11^m-1)=2+v_2(m)=2+a\ge a
\quad(\text{若 }a\ge1),
\]
\[
v_5(11^m-1)=1+v_5(m)=1+d\ge d
\quad(\text{若 }d\ge1),
\]
故 \(11^m\equiv 1\pmod m\)。因此 \(11^{t+m}\equiv 11^t\pmod m\)，即 \(e(A11^t/m)\) 以 \(m\) 为周期。

由于 \(m>40\)，必有 \(a\ge4\) 或 \(d\ge2\)。分两种情形。

**情形 1：\(a\ge4\).** 取
\[
v:=2^{a-3}5^d.
\]
则 \(v_2(v)=a-3\)、\(v\) 为偶数，由 (P5.2) \(v_2(11^v-1)=a-1\)；又 \(v_5(v)=d\)，由 (P5.1) \(v_5(11^v-1)=d+1\)。故
\[
11^v-1=2^{a-1}5^du,
\qquad u\text{ 为奇数}.
\]
于是对任意整数 \(t\)，
\[
e\!\left(\frac{A11^{t+v}}{m}\right)
=e\!\left(\frac{A11^t}{m}\right)
e\!\left(\frac{A11^t(11^v-1)}m\right)
=-e\!\left(\frac{A11^t}{m}\right).
\]
这里因为 \((11^v-1)/m=u/2\)，而 \(A11^tu\) 为奇数，故第二个因子为 \(-1\)。又 \(v\mid m\)，加法 \(t\mapsto t+v\pmod m\) 的每条轨道长度为 \(m/v=8\)。每条轨道上的项逐项乘以 \(-1\)，8 项之和为零。故 (P5.3) 成立。

**情形 2：\(d\ge2\).** 取
\[
v:=2^{a+1}5^{d-2}.
\]
此时 \(v\) 为偶数，\(v_2(v)=a+1\)、\(v_5(v)=d-2\)，故
\[
v_2(11^v-1)=a+3\ge a,\qquad
v_5(11^v-1)=d-1.
\]
因此
\[
11^v-1=2^a5^{d-1}u,
\qquad 5\nmid u.
\]
于是
\[
e\!\left(\frac{A11^{t+v}}m\right)
=e\!\left(\frac{A11^t}m\right)
e\!\left(\frac{A11^tu}{5}\right).
\]
令 \(\zeta_t:=e(A11^tu/5)\)。因 \(5\nmid A11^tu\)，\(\zeta_t\) 是本原五次单位根。轨道 \(t\mapsto t+v\pmod m\) 的长度为
\[
\frac m{\gcd(m,v)}=25.
\]
沿轨道迭代 25 次，乘子依次为 \(1,\zeta_t,\dots,\zeta_t^{24}\)，其中每连续 5 项的和为零，故每条轨道之和为零。因此 (P5.3) 成立。\(\square\)

### 5.2 短指数和估计

对充分大的 \(R\)，令
\[
H_j:=\left\lfloor R^{1/(10\cdot2^j)}\right\rfloor\quad(j\ge1),
\qquad
B_0:=R^{3/4},\qquad
B_j:=B_{j-1}\frac{R}{10H_j}\quad(j\ge1).
\tag{P5.4}
\]
定义
\[
F_j:=\sup_{\substack{\max(41,R^{1/3})\le m\le B_j\\
m=2^a5^d,\ (A,m)=1\\
I\subset[0,2R]\text{ 为至多 }2R\text{ 项的整数区间}}}
\left|\frac1R\sum_{t\in I}e\!\left(\frac{A11^t}{m}\right)\right|.
\tag{P5.5}
\]

**引理 5.3.** 设 \(R\) 充分大，\(J\ge1\) 且 \(2^J=o(\ln R)\)。则
\[
F_j\le C R^{-1/(20\cdot2^j)}\qquad(0\le j\le J),
\tag{P5.6}
\]
特别地 \(F_J\to0\)。若 \(R^{1/3}<m\le B_J\)，上述界适用于相应的指标；若 \(41\le m\le R^{1/3}\)，则
\[
\left|\frac1R\sum_{t\in I}e\!\left(\frac{A11^t}{m}\right)\right|
\le\frac mR\le R^{-2/3}.
\tag{P5.7}
\]

*证明.* 先证 \(F_0\)。对 \(R^{1/3}\le m\le B_0=R^{3/4}\)，由引理 5.2，长度 \(m\) 的完整周期的和为零。区间 \(I\) 长度至多 \(2R\)，去掉完整周期后余下至多 \(m\) 项，故归一化和至多 \(m/R\le B_0/R=R^{-1/4}\)。因此 \(F_0\le C_0R^{-1/4}\)。

设 \(j\ge1\)，取 \(B_{j-1}<m\le B_j\)。令
\[
Y:=\min\left\{\frac R{H_j},\frac m{R^{1/2}}\right\}.
\]
因 \(m\) 的素因子全在 \(\{2,5\}\) 中，可选取 \(s\mid m\) 使
\[
\frac Y5\le s\le Y.
\tag{P5.8}
\]
（从 \(s=1\) 起逐个乘入素因子 \(2\) 或 \(5\)，在超过 \(Y\) 之前停下；最后一个因子至多把已有的 \(s\) 放大 5 倍。）于是 \(sH_j\le R\)。

把差分不等式 (P1.4) 用于 \(z_t=e(A11^t/m)\) 与位移 \(s\)、移位个数 \(H_j\)。差分项为
\[
\sum_t e\!\left(\frac{A11^t(11^{hs}-1)}m\right).
\]
记
\[
g:=\gcd(m,11^{hs}-1),\qquad m':=\frac mg,\qquad
A':=\frac{A(11^{hs}-1)}g.
\]
约分后 \((A',m')=1\)，且差分项化为模 \(m'\) 的同类指数和。下面估计 \(m'\)。

由 (P5.1)–(P5.2) 及 \(s\mid m\)，有 \(s\mid11^{hs}-1\)：对 \(p=5\) 直接由 (P5.1)；对 \(p=2\)，若 \(s\) 为偶数则 \(hs\) 为偶数，\(v_2(11^{hs}-1)=2+v_2(hs)\ge v_2(s)\)，若 \(s\) 为奇数则无需证。故 \(s\mid g\)。另一方面，
\[
v_2(g)\le
\begin{cases}
2+v_2(hs),&hs\text{ 偶},\\
1,&hs\text{ 奇},
\end{cases}
\le 3+v_2(hs)=v_2(40hs),
\]
同理 \(v_5(g)\le1+v_5(hs)=v_5(40hs)\)，故
\[
s\le g\le40hs.
\tag{P5.9}
\]
因此
\[
\frac{R^{1/2}}{40H_j}\le m'=\frac mg\le\frac ms
\le\max\left\{\frac{5mH_j}{R},\,5R^{1/2}\right\}
\le B_{j-1}.
\tag{P5.10}
\]
（最后一步用 \(m\le B_j=B_{j-1}R/(10H_j)\) 以及 \(B_{j-1}\ge B_0=R^{3/4}\ge5R^{1/2}\) 对 \(R\) 充分大成立。）左端至少 \(R^{9/20}/40\ge R^{1/3}\)，且当 \(R\) 充分大时 \(m'>40\)。故 \(m'\) 落在 \(F_{j-1}\) 的定义范围内，相关项的归一化和至多 \(F_{j-1}\)。于是
\[
F_j^2\le\frac6{H_j}+6F_{j-1}.
\tag{P5.11}
\]
与第 4 节相同，由 \(2^J=o(\ln R)\) 得 \(H_j\ge2\) 及 \(1/H_j\le2R^{-1/(10\cdot2^j)}\)，再用 §1.5 的递归得 (P5.6)。

最后，若 \(41\le m\le R^{1/3}\)，去掉完整周期后余项至多 \(m\)，故归一化和至多 \(m/R\le R^{-2/3}\)，这就是 (P5.7)。\(\square\)

### 5.3 合并各层

固定正整数 \(u\)。先丢弃 \(n\le\sqrt N\)，其贡献为 \(O(\sqrt N/N)=o(1)\)。令
\[
K_N:=g(N).
\]
由 (U) 得 \(K_N=O(\ln N\ln\ln N)\)；由假设 \(g(n)\to\infty\) 得 \(K_N\to\infty\)。按 \(g(n)=k\) 分层：
\[
I_k:=\{n:g(n)=k\},\qquad
\rho_k:=|I_k\cap(\sqrt N,N]|.
\]
因 \(g\) 非降，每层是整数区间，且非空层的个数至多 \(K_N+1\)。

把层分为两类。**短层：** \(\rho_k<N/(\ln N)^3\)。其总长度至多
\[
(K_N+1)\frac N{(\ln N)^3}=o(N).
\tag{P5.12}
\]
**长层：** \(\rho_k\ge N/(\ln N)^3\)。下面证明每个长层上的对应指数和都是 \(o(\rho_k)\)，且该 \(o(1)\) 对长层一致。

固定一个长层，记
\[
R:=\rho_k,\qquad
d_k:=\gcd(u,10^k),\qquad
m_k:=\frac{10^k}{d_k},\qquad
A_k:=\frac u{d_k}.
\]
则 \((A_k,m_k)=1\)，\(m_k=2^a5^d\)，且 \(m_k\ge10^k/u\to\infty\)。当 \(m_k\le40\) 时，\(10^k/u\le40\)，故 \(k=O_u(1)\)；这样的层只有有限多个，总长度有界，对充分大 \(N\) 全部属于短层，已由 (P5.12) 吸收。以下设 \(m_k>40\)。在层 \(I_k\) 上
\[
X_n=\{11^n/10^k\},\qquad
e(uX_n)=e\!\left(\frac{A_k11^n}{m_k}\right).
\]
把该层写为 \(n=n_0+t\)（\(0\le t<\rho_k\)，\(n_0\) 为 \(I_k\cap(\sqrt N,N]\) 的最小下标），则
\[
e\!\left(\frac{A_k11^n}{m_k}\right)
=e\!\left(\frac{A_k'11^t}{m_k}\right),
\]
其中 \(A_k'\equiv A_k11^{n_0}\pmod{m_k}\) 且 \((A_k',m_k)=1\)。故可直接对整层 \(I_k\cap(\sqrt N,N]\) 使用引理 5.3，参数为 \(R=\rho_k\) 与 \(m=m_k\)。

由 \(R\ge N/(\ln N)^3\)，
\[
\ln R=\ln N+O(\ln\ln N),\qquad
\log_2\ln R=\log_2\ln N+o(1).
\tag{P5.13}
\]
又 \(m_k\le10^{K_N}\)，故
\[
\log_Rm_k
\le\frac{K_N\ln10}{\ln N-3\ln\ln N}
=\frac{K_N\ln10}{\ln N}+o(1).
\tag{P5.14}
\]
由 (U)，对每个长层都有
\[
\log_2\ln R-\log_Rm_k
\ge\log_2\ln N-\frac{K_N\ln10}{\ln N}-o(1)
\longrightarrow+\infty.
\tag{P5.15}
\]
这个估计对全部长层一致：最坏情形是 \(k=K_N\) 与 \(R=N/(\ln N)^3\)。

现在若 \(m_k\le R^{1/3}\)，由 (P5.7)，归一化和为 \(O(R^{-2/3})=o(1)\)。若 \(m_k>R^{1/3}\)，取 \(J_k:=\lceil\log_Rm_k\rceil\)。由 (P5.15) 得 \(2^{J_k}=o(\ln R)\)。又由 \(H_i\ge1\) 与 \(J_k=O(\ln\ln N)\) 有
\[
B_{J_k}\ge R^{J_k+3/4}/10^{J_k}\ge R^{J_k}\ge m_k
\]
对充分大的 \(R\) 成立。故由 (P5.6)，归一化和为
\[
O\!\left(R^{-1/(20\cdot2^{J_k})}\right)=o(1).
\]
两种情形的 \(o(1)\) 对长层一致。因此存在 \(o(1)\) 量 \(\eta_N\to0\)，使每个长层上的指数和绝对值不超过 \(\eta_N\rho_k\)。对长层求和：
\[
\left|\sum_{\substack{k\\\rho_k\ge N/(\ln N)^3}}
\sum_{n\in I_k\cap(\sqrt N,N]}e(uX_n)\right|
\le\eta_N\sum_{\text{长层}}\rho_k
\le\eta_NN=o(N).
\]
短层用平凡界，贡献至多 (P5.12)。故
\[
\left|\frac1N\sum_{n\le N}e(uX_n)\right|\longrightarrow0
\]
对每个固定正整数 \(u\) 成立。负频率由共轭得到；对可数多个正整数 \(u\) 取交并用 Weyl 判别法，定理 4 得证。\(\square\)

---

## 6. 定理 5 的证明

### 6.1 Koksma 带

对 \(k\ge1\)，记
\[
h_k(\theta):=\{10^{k-1+\theta}\},\qquad
b_k:=\int_0^1h_k(\theta)\,d\theta.
\]
由 (P2.15)，\(|b_k-1/2|\ll10^{-k}\)。下面计算 \(h_k\) 的总变差。令 \(z=10^{k-1+\theta}\)，当 \(\theta\) 从 \(0\) 变到 \(1\) 时，\(z\) 从 \(A=10^{k-1}\) 单调增加到 \(10A\)。函数 \(\{z\}\) 在每个单位区间上从 \(0\) 增到 \(1\)，在整数点跳回 \(0\)。共有 \(9A\) 个单位区间，故总变差至多
\[
2\cdot9A=18\cdot10^{k-1}<2\cdot10^k.
\tag{P6.1}
\]
对均匀性，需要对 Weyl 检验函数作 Koksma 估计。固定非零整数 \(h\)，令
\[
g_{k,h}(\theta):=e\!\left(h10^{k-1+\theta}\right)
=e\!\left(hh_k(\theta)\right).
\]
则 \(g_{k,h}\) 是 1-周期函数，其总变差不超过 \(2\pi|h|V(h_k)\ll|h|10^k\)，而其 Haar 平均为
\[
\int_0^1g_{k,h}(\theta)\,d\theta=\mu_{k,h}=c_{k,h}(0).
\]
由 Koksma 不等式，对任意起点 \(n_0\) 和任意长度 \(M\ge1\) 的连续整数段 \(I\)，
\[
\left|\frac1M\sum_{n\in I}e(hX_n)-\mu_{k,h}\right|
\le C|h|10^kD_M(\alpha).
\tag{P6.2}
\]
这里用到 \(\{n\alpha\}=\{n_0\alpha+j\alpha\}\)（\(j=0,\dots,M-1\)）的偏差与 \(D_M(\alpha)\) 相同；起点平移不改变偏差。当 \(k=0\) 时 \(h_0\) 未在此定义；由 \(f(n)\to\infty\)，层 \(\{n:f(n)=0\}\) 只有有限项，其贡献为 \(O(1/N)\)，以下吸收进误差项。故只需考虑 \(k\ge1\) 的层。

现在设 \(0<\delta\le1\)，\(D_M(\alpha)\le C_\delta M^{-\delta}\)。取 \(c'<\delta/\ln10\)，使最终 \(f(n)\le c'\ln n\)；记
\[
\rho:=c'\ln10<\delta.
\]
固定大 \(N\) 与固定 \(h\ne0\)，令 \(K:=f(N)\)。由 \(f\) 非降，\([1,N]\) 分成完整层 \(I_k\)（\(k<K\)）与当前层 \(I_K\) 的一个前缀，后者长度记为 \(R\le N\)，层长记为 \(N_k=|I_k|\)。把 Weyl 和写成
\[
\frac1N\sum_{n=1}^Ne(hX_n)
=\frac1N\sum_{n=1}^N\bigl(e(hX_n)-\mu_{f(n),h}\bigr)
+\frac1N\sum_{n=1}^N\mu_{f(n),h}.
\tag{P6.3}
\]
由 (P6.2)，第一项中完整层的贡献至多
\[
\frac{C|h|}{N}\sum_{k<K}N_k10^kD_{N_k}(\alpha),
\tag{P6.4}
\]
当前前缀的贡献至多
\[
\frac{C|h|}{N}R10^KD_R(\alpha).
\tag{P6.5}
\]
由 \(1-\delta\ge0\)、\(N_k\le N\)，以及 \(\sum_{k<K}10^k\ll10^K\)，
\[
\frac1N\sum_{k<K}N_k10^kD_{N_k}(\alpha)
\le\frac C N\sum_{k<K}10^kN_k^{1-\delta}
\le CN^{-\delta}\sum_{k<K}10^k
\ll N^{-\delta}10^K
\le N^{\rho-\delta}\to0,
\]
因为 \(10^K\le10^{c'\ln N}=N^\rho\)。对当前前缀，由 \(R\le N\) 与 \(\delta\le1\)，
\[
\frac1NR10^KD_R(\alpha)
\le CN^{-1}10^KR^{1-\delta}
\le CN^{-\delta}10^K
\le N^{\rho-\delta}\to0.
\]
故 (P6.3) 的第一项趋于 \(0\)。

再看第二项。由 (P2.1) 的 \(r=0\) 估计，
\[
|\mu_{k,h}|\ll\frac{10^{-k}}{|h|},
\]
而 \(f(n)\to\infty\)，故 \(\mu_{f(n),h}\to0\)。于是
\[
\frac1N\sum_{n=1}^N\mu_{f(n),h}\longrightarrow0.
\]
因此对每个固定 \(h\ne0\)，
\[
\frac1N\sum_{n=1}^Ne(hX_n)\longrightarrow0.
\]
由 Weyl 判别法，\(X_n(f)\) 均匀分布。定理 5 的第一部分得证。

### 6.2 Gouillon 显式线性型下界

先证明该文 (4.6)–(4.8)。设 \(q\ge1\)、\(p\in\mathbb Z\)。若 \(p\le0\) 或 \(p\ge2q\)，则
\[
\left|\alpha_0-\frac pq\right|\ge 0.95,
\]
而该文 (4.6) 的右端常数 \(c\) 极小，故不等式成立。以下设 \(0<p<2q\)。

在 Gouillon 的 Corollary 2.4 中取
\[
\alpha_1=11,\quad \alpha_2=10,\quad b_1=q,\quad b_2=p,\quad
D=1,\quad A_1=11,\quad A_2=10.
\]
则 \(\ln11,\ln10\) 是正实数且 \(\mathbb Q\)-线性无关（否则 \(11^a10^b=1\) 与唯一分解矛盾），且
\[
E=1+\min\left\{\frac{\ln11}{\ln11},\frac{\ln10}{\ln10}\right\}=2,\qquad
E^*=2.
\]
条件 \(E\le\min\{A_1^{1/2},A_2^{1/3}\}=\min\{\sqrt{11},\sqrt[3]{10}\}\) 成立。记
\[
\eta_0:=265\ln2=183.6840028\ldots,
\]
\[
C_b:=\frac1{\ln10}+\frac2{\ln11}=1.2683592647\ldots,
\]
\[
\kappa_4:=\ln C_b+\ln2-\ln\ln2-2.27=-0.9726157511\ldots .
\]
由 \(0<p<2q\)，参数
\[
b=\frac q{\ln10}+\frac p{\ln11}\le C_bq.
\]
Corollary 2.4 的 \(h\) 满足
\[
h=\max\{\log b+\ln2-\ln\ln2-2.27,\;265\ln2,\;150\ln2\}
=\max\{\log b-1.2103399\ldots,\;\eta_0\}.
\]
分两种情形。若 \(\log q+\kappa_4\ge\eta_0\)，则 \(\log b-1.2103\ldots\le\log q+\kappa_4\)，故 \(h\le\log q+\kappa_4\)，从而
\[
|q\ln11-p\ln10|
\ge e^{-K_4(\log q+\kappa_4)}
=e^{-K_4\kappa_4}q^{-K_4}
\ge e^{-K_4\eta_0}q^{-K_4},
\]
这里最后一步用 \(\kappa_4<\eta_0\)。
若 \(\log q+\kappa_4<\eta_0\)，则 \(h=\eta_0\)，从而
\[
|q\ln11-p\ln10|\ge e^{-K_4\eta_0}
\ge e^{-K_4\eta_0}q^{-K_4}.
\]
两种情形都给出
\[
|q\ln11-p\ln10|\ge e^{-K_4\eta_0}q^{-K_4}.
\]
除以 \(q\ln10\) 得
\[
\left|\log_{10}11-\frac pq\right|
\ge\frac{e^{-K_4\eta_0}}{\ln10}q^{-(K_4+1)}.
\]
这就证明了该文 (4.6)，其中 \(c=e^{-(265\ln2)K_4}/\ln10\)。因此
\[
\mu(\log_{10}11)\le K_4+1.
\]
注意这里 \(K_4=8550\frac{(\ln11)(\ln10)}{(\ln2)^2}=98256.4553878043\ldots\)：在 Gouillon 的指数中，\((\ln2)^3\) 的分母与 \(\log E^*=\ln2\) 的分子相消，留下 \((\ln2)^2\)。

### 6.3 型—偏差关系与显式阈值

**引理 6.1.** 设 \(\tau>1\)、\(c>0\)，且
\[
\|q\alpha\|\ge c\,q^{-\tau}\qquad(q\ge1).
\tag{P6.6}
\]
则对每个 \(\varepsilon>0\)，
\[
D_N(\alpha)\ll_{\tau,c,\varepsilon}N^{-1/\tau+\varepsilon}.
\tag{P6.7}
\]

*证明.* 取 \(H=\lfloor N^{1/\tau}\rfloor\)。由 Erdős–Turán，
\[
D_N(\alpha)\le\frac1{H+1}+\sum_{h=1}^H\frac{|\widehat\mu_N(h)|}{h},
\qquad
\widehat\mu_N(h)=\frac1N\sum_{n=1}^Ne(nh\alpha).
\]
由几何级数估计，
\[
|\widehat\mu_N(h)|\le\frac1{N\|h\alpha\|}.
\]
故
\[
D_N(\alpha)\le\frac1H+\frac1N\sum_{h=1}^H\frac1{h\|h\alpha\|}.
\tag{P6.8}
\]
下面按二进区间 \(U\le h<2U\) 分组。由 (P6.6)，对 \(h,h'\in[U,2U)\)、\(h\ne h'\)，
\[
\|(h-h')\alpha\|\ge c|h-h'|^{-\tau}\ge c(2U)^{-\tau}.
\]
故点列 \(\{h\alpha\}_{U\le h<2U}\) 在圆周上以 \(\gg U^{-\tau}\) 的间距分离。把它们到 \(0\) 的距离排序为 \(d_1\le d_2\le\cdots\)，则 \(d_j\gg jU^{-\tau}\)，从而
\[
\sum_{U\le h<2U}\frac1{\|h\alpha\|}
\ll U^\tau\sum_{j\le2U}\frac1j
\ll U^\tau\log(2U).
\tag{P6.9}
\]
于是
\[
\frac1N\sum_{U\le h<2U}\frac1{h\|h\alpha\|}
\ll\frac1N\cdot\frac1U\cdot U^\tau\log(2U)
\ll\frac{U^{\tau-1}\log(2U)}N.
\]
对二进 \(U\le H\) 求和，
\[
\frac1N\sum_{h=1}^H\frac1{h\|h\alpha\|}
\ll\frac{H^{\tau-1}\log(2H)}N.
\]
代入 (P6.8) 并用 \(H=\lfloor N^{1/\tau}\rfloor\)，
\[
D_N(\alpha)\ll N^{-1/\tau}+N^{-1}N^{(\tau-1)/\tau}\log N
\ll N^{-1/\tau}\log N
\ll_\varepsilon N^{-1/\tau+\varepsilon}.
\]
证毕。\(\square\)

现在对 \(\alpha_0=\log_{10}11\) 应用该文 (4.6)：
\[
\|q\alpha_0\|
\ge c\,q^{-K_4}\qquad(q\ge1).
\]
由引理 6.1（取 \(\tau=K_4\)），对每个 \(\varepsilon>0\)，
\[
D_N(\alpha_0)\ll_\varepsilon N^{-1/K_4+\varepsilon}.
\]
令 \(L:=\limsup_{n\to\infty}f(n)/\ln n\)。由假设
\[
L<\frac1{K_4\ln10}.
\]
取 \(\delta\) 使
\[
L\ln10<\delta<\frac1{K_4},
\]
并令 \(\varepsilon:=1/K_4-\delta>0\)。则 \(D_N(\alpha_0)\ll N^{-\delta}\)，且最终 \(f(n)<(\delta/\ln10)\ln n\)。由定理 5 的第一部分（即本节的 Koksma 带），\(X_n(f)\) 均匀分布；这就证明了该文 (4.10)。定理 5 证毕。\(\square\)

---

## 7. 定理 6 的证明

### 7.1 两个常数估计

**引理 7.1.** 对每个 \(k\ge1\)，令 \(x:=a_{k-1}=1/(2^{k+1}-2)\)。则
\[
C_{P,x}\le3.586\cdot4^k.
\tag{P7.1}
\]
并且
\[
B_k\le B^*:=2209.7254355\ldots<2210.
\tag{P7.2}
\]

*证明.* 先证 (P7.1)。因为 \(x\in(0,1/2]\) 且
\[
C_{P,x}=\frac1{(1-2^{-x})(1-5^{-x})},
\]
对 \(0<u\le\frac12\ln5<1\) 用 \(1-e^{-u}\ge u-\frac12u^2\)，得
\[
C_{P,x}
\le\frac1{x^2\ln2\ln5}
\frac1{(1-\frac{x\ln2}{2})(1-\frac{x\ln5}{2})}.
\]
由 \(x=1/(2^{k+1}-2)\) 得 \(2^{k+1}=(1+2x)/x\)，故
\[
4^k=\frac{(1+2x)^2}{4x^2}.
\]
令
\[
F(x):=(1+2x)^2\left(1-\frac{x\ln2}{2}\right)
\left(1-\frac{x\ln5}{2}\right).
\]
则
\[
\frac{C_{P,x}}{4^k}\le\frac4{(\ln2)(\ln5)F(x)}.
\]
下面验证 \(F(x)\ge1\)。记 \(a=\frac{\ln2}{2}\)、\(b=\frac{\ln5}{2}\)。直接求导得
\[
F'(x)=(1+2x)H(x),
\]
其中
\[
H(x)=8abx^2+(2ab-6(a+b))x+4-(a+b).
\]
这是开口向上的二次式，其顶点
\[
x_0=\frac{6(a+b)-2ab}{16ab}=1.423\ldots>\frac12.
\]
故 \(H\) 在 \([0,1/2]\) 上的最小值在 \(x=1/2\) 取得；而
\[
H(1/2)=4-4(a+b)+3ab=0.2317\ldots>0.
\]
所以 \(F'(x)>0\) 对 \(x\in(0,1/2]\) 成立。由 \(F(0)=1\) 得 \(F(x)\ge1\)，于是
\[
\frac{C_{P,x}}{4^k}\le
\frac4{(\ln2)(\ln5)}
=3.5855873\ldots<3.586.
\]
这就证明了 (P7.1)。

再证 (P7.2)。由 \(a_{k-1}=1/(2^{k+1}-2)\in(0,1/2]\)，且 \(C_{P,x}\) 关于 \(x>0\) 递减，故
\[
2^{1+a_{k-1}}\le2^{3/2},\quad
10^{a_{k-1}}\le\sqrt{10},\quad
C_{P,1-a_{k-1}}\le C_{P,1/2}.
\]
因此
\[
B_k^2\le B^* B_{k-1},
\]
其中 \(B^*=2^{3/2}\cdot40\cdot\sqrt{10}\cdot C_{P,1/2}\)。直接计算
\[
B^*=2209.7254355\ldots<2210.
\]
因 \(B_0=40\le B^*\)，归纳得 \(B_k\le B^*\)。\(\square\)

### 7.2 递推上界与基例

由 (P7.1)、(P7.2) 以及 \(C_{P,1+a_{k-1}}\le C_{P,1}=2.5\)，对 \(k\ge10\)，若 \(A_{k-1}\le143.5\cdot4^{k-1}\)，则
\[
A_k^2
\le160(143.5\cdot4^{k-1}+2210)(3.586\cdot4^k)+20
+80\cdot143.5\cdot4^{k-1}\cdot2.5.
\tag{P7.3}
\]
右端除以 \((143.5\cdot4^k)^2\) 等于
\[
0.9995818815\ldots
+61.9254622\ldots\cdot4^{-k}
+\frac{20}{143.5^2\cdot16^k}.
\tag{P7.4}
\]
在 \(k=10\) 处该值为 \(0.9996409382\ldots<1\)，并且关于 \(k\ge10\) 单调递减。故
\[
A_k^2<(143.5\cdot4^k)^2,
\]
从而 \(A_k<143.5\cdot4^k\) 对所有 \(k\ge10\) 成立。

剩下 \(k=1,\dots,9\) 的基例。由该文递推 (5.1)–(5.2) 作向外取整的有理区间计算（每一步对根式和分式都取严格上界），得到下表的上界：

| \(k\) | \(A_k\le\) | \(B_k\le\) |
|---:|---:|---:|
| 1 | 202 | 298 |
| 2 | 1774 | 348 |
| 3 | 8064 | 306 |
| 4 | 33527 | 265 |
| 5 | 137787 | 238 |
| 6 | 563196 | 222 |
| 7 | 2288482 | 213 |
| 8 | 9250505 | 207 |
| 9 | 37247189 | 204 |

逐项代入可核验：

- \(A_k\le143.5\cdot4^k\) 对 \(k=1,\dots,9\) 成立；
- \(B_k\le2210\) 对 \(k=1,\dots,9\) 成立；
- \(A_k+B_k\le144\cdot4^k\) 对 \(k=1,\dots,6\) 成立。

对 \(k\ge7\)，由 \(B_k\le2210\le\frac12\cdot4^k\) 及已证的 \(A_k\le143.5\cdot4^k\)，得到
\[
A_k+B_k\le143.5\cdot4^k+\frac12\cdot4^k
=144\cdot4^k.
\]
结合 \(k=1,\dots,9\) 的基例与 \(k\ge10\) 的归纳，\(A_k\le143.5\cdot4^k\) 与 \(A_k+B_k\le144\cdot4^k\) 对所有 \(k\ge1\) 成立。定理 6(i) 证毕。

最后，Vandehey 的 Theorem 5.1 把 Corollary 1.3 的常数归约为该文递推 (5.1)–(5.2) 中 \(A_k,B_k\) 的界。在其归一化 \(P=\{2,5\},Q=10,M=40,s=2\) 下，上述 \(A_k\le143.5\cdot4^k\)、\(A_k+B_k\le144\cdot4^k\) 给出
\[
C_1=144,\qquad C_2=4.
\]
这就证明了定理 6(ii)。\(\square\)

---

## 8. 命题 7 与命题 8 的证明

### 8.1 命题 7

**(1) 有界扰动.** 设 \(f_0\) 最终可容许且 \(f_0(n)\le L_n-2\) 对 \(n\ge N_0\) 成立。令
\[
y_n:=X_n(f_0),\qquad E:=[1/100,1/10),\qquad
c_n:=\mathbf 1_E(y_n)\quad(n\ge N_0),
\]
并对 \(n<N_0\) 或余量条件失败的有限多个 \(n\) 取 \(c_n=0\)。定义 \(f(n):=f_0(n)+c_n\)。则 \(0\le f(n)\le f_0(n)+1\le L_n-1\) 对充分大 \(n\) 成立，故 \(f\) 最终可容许。

由 \(X_n(f_0+c_n)=\{10^{c_n}y_n\}\)：

- 若 \(c_n=0\)，则 \(X_n(f)=y_n\notin E\)；
- 若 \(c_n=1\)，则 \(y_n\in E=[0.01,0.1)\)，从而 \(10y_n\in[0.1,1)\)。因为小数部分在 \([0,1)\) 内，\(\{10y_n\}=10y_n\notin E\)。

故 \(X_n(f)\notin E\) 对所有充分大的 \(n\) 成立。因 \(|E|=0.09>0\)，\(X_n(f)\) 不可能均匀分布。这就证明了该文 (6.1)。

**(2) 字面 B 为假.** 取 \(f_0(n)=\lfloor\beta n\rfloor\)（\(0<\beta<\alpha\)）。因为
\[
L_n-f_0(n)=\lfloor n\alpha\rfloor+1-\lfloor\beta n\rfloor
\sim(\alpha-\beta)n\longrightarrow\infty,
\]
故 \(f_0(n)\le L_n-2\) 对充分大 \(n\) 成立。由 (1)，存在
\[
f(n)=\lfloor\beta n\rfloor+c_n=\beta n+O(1)
\]
使 \(X_n(f)\) 不均匀。故 B 的字面陈述为假。

**(3) A 的任意有界扰动版本为假.** 取 \(f_0(n)=\lfloor n^\beta\rfloor\)。因 \(n^\beta=o(n)\) 而 \(L_n\sim\alpha n\)，同样有 \(f_0(n)\le L_n-2\) 对充分大 \(n\) 成立。由 (1) 得到 \(f=f_0+c_n\)，满足
\[
|f(n)-n^\beta|\le1,
\]
但 \(X_n(f)\) 不均匀。故 A 必须坚持精确的 floor，不能放宽为任意 \(O(1)\) 扰动。

**(4) PWE 原始形式为假.** 取 \(s(n)=1\)、\(\ell(n)=L_n\)，即取整个 \(11^n\)。这等价于 \(f(n)=0\)，此时
\[
X_n(f)=\{10^{-1+\{n\alpha\}}\}\in[0.1,1),
\]
不均匀。又扰动 \(c_n=\mathbf 1_E(y_n)\) 由 \(\alpha,n\) 与轨道数字决定，属于可计算的有界扰动；故仅附加“可计算”或“不显式读取运行结果”并不能排除此类结构。

**(5) \(B'(\alpha-1)\Rightarrow C\)，反向未知.** 若 \(B'(\alpha-1)\) 对全部固定整数 \(C\) 成立，取 \(C=1\) 得
\[
f(n)=\lfloor(\alpha-1)n\rfloor+1
=\lfloor\alpha n\rfloor-n+1
=L_n-n,
\]
这正是 C。更强地，若只假设 \(f_0(n)=L_n-n-1\) 均匀，则因 \(y\mapsto\{10y\}\) 保持 Lebesgue 测度，\(X_n(f_0+1)=\{10X_n(f_0)\}\) 也均匀，仍得到 C。

反向未知。C 只控制 \(y_n=\{1.1^n\}\) 的边际分布，不控制首位数字与 \(y_n\) 的联合分布。抽象地，取任意均匀序列 \(y_n\) 并令 \(x_n=y_n/10\)，则 \(\{10x_n\}=y_n\) 均匀而 \(x_n\in[0,0.1)\) 不均匀；这说明仅凭边际均匀性不能推出均匀的提升。但这一抽象例子不能判定实际序列的反向命题。

**(6) 固定平移.** 对整数 \(c\ge0\)，
\[
X_n(f+c)=\{10^{f(n)+c-1+\{n\alpha\}}\}
=\{10^cX_n(f)\}.
\]
故加固定非负常数不改变均匀性。负平移没有这种不变性：映射 \(y\mapsto\{y/10\}\) 把 Lebesgue 测度推到 \([0,0.1)\) 上的均匀测度。

**(7) 固定窗口的非均匀例子.** 取 \(f(n)=0\)，则 \(X_n\in[0.1,1)\)，不可能均匀。取 \(f(n)=L_n-k\)（固定 \(k\ge1\)），则
\[
X_n(f)=\{11^n/10^k\}.
\]
由于 \(\gcd(11,10)=1\)，序列 \(11^n\bmod10^k\) 是周期的，故 \(X_n(f)\) 仅取有限多个值，不均匀。这说明固定窗口的均匀性依赖窗口高度趋于无穷。

**(8) 无已知归约.** A 的窗口高度为 \(n^\beta\)，B′ 为线性高度；两者的长度尺度不同。B′ 的全称版包含 C，因此若以 B′ 的全称版为主定理，就必须同时处理 C；它不是绕开 C 的途径。A 与 B′、C 之间没有已知的互相归约。这些是结构观察，不是不可能性定理。

### 8.2 命题 8

**(a)** 由 (P6.1)，\(h_k\) 在 \([0,1]\) 上的总变差至多 \(2\cdot10^k\)；另一方面，\(9\cdot10^{k-1}\) 个单调分支各贡献至少 \(1\) 的变差，故 \(V(h_k)\gg10^k\)，即 \(V(h_k)\asymp10^k\)。由 (P2.15)，\(|b_k-1/2|\ll10^{-k}\)。Koksma 不等式给出
\[
\left|\frac1M\sum_{n\in I}h_k(\{n\alpha\})-\frac12\right|
\le C\bigl(10^kD_M(\alpha)+10^{-k}\bigr),
\]
这就是该文 (7.1)。在单个 \(k\)-层上，误差同时含 \(10^kD_M\) 与 \(10^{-k}\)；当 \(k\) 随 \(M\) 增长时，这一估计只能用到 \(10^kD_M=o(1)\)，即 \(k\lesssim\log M\) 的尺度。

**(b)** 在定理 3 的证明中，实指数和估计要求 \(J=\lceil\log_R T_{\max}\rceil\) 满足 \(2^J=o(\ln R)\)。若 \(f=(\ln n)^{3/2}\)，则在应用中有 \(T_{\max}\asymp10^{f}\)、\(\ln R\asymp\ln n\)，故
\[
J\asymp\frac{f\ln10}{\ln R}
\asymp(\ln n)^{1/2}
\asymp(\ln R)^{1/2}.
\]
而 \(2^J=o(\ln R)\) 只允许 \(J\lesssim\log_2\ln R\)。两者相差一个幂次，现有递归不能到达 \(f=(\ln n)^{3/2}\)。

**(c)** 在定理 4 的证明中，参数 \(R\) 是长层长度，\(m\le10^{g(N)}\)，且 \(J\asymp\log_R m\asymp g\ln10/\ln n\)。预算 \(2^J=o(\ln R)\) 等价于
\[
\log_2\ln R-\frac{g\ln10}{\ln n}\longrightarrow+\infty.
\]
在零余量 \(g=c_*\ln n\ln\ln n\) 处，该差为 \(o(1)\)，故预算不成立。在 \(g\asymp n\) 时，\(J\asymp n/\ln n\)，且在 \(n\asymp N\) 处模数 \(m=10^g\) 满足 \(m\gg N\)，完整周期分解和短段估计都失效；A、B′、C 均不属于定理 4 的范围。

**(d)** 定理 1 与定理 2 的例外集都是零测集，其补集可以包含任意事先指定的点。证明中只使用了 \(\alpha\) 的 Lebesgue 测度，没有使用 \(\alpha_0=\log_{10}11\) 的连分数、线性型下界或 \(11/10\) 的算术结构，故不能判定 \(\alpha_0\) 是否属于好集合。定理 1、2 与定理 3–5 之间没有逻辑蕴含关系。\(\square\)

---

## 参考文献

1. J. Vandehey, *Differencing methods for Korobov-type exponential sums*, J. Anal. Math. **138** (2019), 405–439; arXiv:1606.07911.
2. N. Gouillon, *Explicit lower bounds for linear forms in two logarithms*, J. Théor. Nombres Bordeaux **18** (2006), 125–146.
3. A. Baker, *Linear forms in the logarithms of algebraic numbers*, Mathematika **13** (1966), 204–216; A. Baker, *Transcendental Number Theory*, Cambridge University Press, 1975.
4. P. Erdős, P. Turán, *On a problem in the theory of uniform distribution I, II*, Indag. Math. **10** (1948), 370–378, 406–413.
5. L. Kuipers, H. Niederreiter, *Uniform Distribution of Sequences*, Wiley, 1974.
6. J. F. Koksma, *Ein mengentheoretischer Satz über die Gleichverteilung modulo Eins*, Compositio Math. **2** (1935), 250–258.
7. H. Weyl, *Über die Gleichverteilung von Zahlen mod. Eins*, Math. Ann. **77** (1916), 313–352.
8. S. W. Graham, G. Kolesnik, *Van der Corput's Method of Exponential Sums*, London Mathematical Society Lecture Note Series **126**, Cambridge University Press, 1991.
9. N. Chenavier, D. Schneider, *On the discrepancy of powers of random variables*, arXiv:1705.04626.
