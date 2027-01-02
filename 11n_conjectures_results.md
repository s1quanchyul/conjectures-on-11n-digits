# \(11^n\) 十进制截断族：猜想与结果

**摘要.** 设 \(\alpha=\log_{10}11\)，\(L_n=\lfloor n\alpha\rfloor+1\)，并记
\[
X_n(f)=\left\{10^{f(n)-1+\{n\alpha\}}\right\}
      =\frac{11^n\bmod 10^{\,L_n-f(n)}}{10^{\,L_n-f(n)}} .
\]
本文整理十进制截断族中的主要猜想与已有结论。固定 \(\alpha=\log_{10}11\) 的猜想 A、B′、C 仍未解决；其中 C 等价于 \(\{1.1^n\}\) 的均匀分布问题。本文的两条主线是：第一，对每个固定窗口 \(f\)，当 \(\alpha\) 按 Lebesgue 测度几乎处处变化时，均匀分布有一个完整的充要条件，即 \(f(n)\) 按自然密度趋于无穷；第二，在固定 \(\alpha\) 方向，利用有限型与模 \(10^k\) 的周期结构，可分别从高位和低位得到两条确定性边界，并给出一个完全显式的阈值。本文同时整理短指数和常数的压缩结果、有界扰动反例以及现有方法的适用范围；在几乎处处方向还给出参数同时性、层平均二阶矩以及分段常值窗口的结构推论。所有证明见《\(11^n\) 十进制截断族：证明》。

**关键词.** 均匀分布；十进制数字；指数和；丢番图逼近；有限型；截断窗口。

---

## 1. 问题与定义

### 1.1 十进制窗口

固定
\[
\alpha=\log_{10}11\in(1,2),\qquad L_n=\lfloor n\alpha\rfloor+1 .
\]
由于 \(10^{L_n-1}\le 11^n<10^{L_n}\)，整数 \(11^n\) 恰有 \(L_n\) 位十进制数字。设
\[
f:\mathbb N\to\mathbb Z_{\ge 0},\qquad g(n):=L_n-f(n).
\]
若最终 \(0\le f(n)\le L_n-1\)，即 \(1\le g(n)\le L_n\)，则称 \(f\) 为**可容许窗口**；它表示从 \(11^n\) 的最高位起删去 \(f(n)\) 位，保留最后的 \(g(n)\) 位。定义
\[
X_n(f):=\left\{10^{\,f(n)-1+\{n\alpha\}}\right\}.
\tag{1.1}
\]
因为
\[
n\alpha-g(n)=f(n)-1+\{n\alpha\},
\]
所以
\[
X_n(f)
=\left\{\frac{11^n}{10^{g(n)}}\right\}
=\frac{11^n\bmod 10^{g(n)}}{10^{g(n)}}.
\tag{1.2}
\]
这里 \(\gcd(11,10)=1\)，故余数不为零。式 (1.1) 也把窗口延拓为公式定义；此时 \(f\) 不必满足可容许性，也不必单调。涉及实际十进制截断时，另行要求 \(f\) 最终可容许。

称 \(f\) 为从**高位向内**的窗口（顶侧），称 \(g=L_n-f\) 为从**低位向内**的保留位数（底侧）。两种视角不可混淆：A、B′、C 都有 \(g=L_n-f\) 的线性量级；其中 A 的 \(f(n)=\lfloor n^\beta\rfloor\) 是次线性的，B′ 与 C 的 \(f\) 是线性的。底侧边界只控制 \(g\) 很小的区域，因此不触及 A、B′、C。

对 \([0,1)\) 上的概率测度 \(\mu\)，记
\[
D(\mu)=\sup_{I\subset[0,1)\text{ 为区间}}\bigl|\mu(I)-|I|\bigr|.
\]
记
\[
D_N(f,\alpha):=D\!\left(\frac1N\sum_{n=1}^N\delta_{X_n(f)}\right).
\]
称 \(X_n(f)\) 在 \([0,1)\) 上**均匀分布**，若对每个区间 \(I\subset[0,1)\)，
\[
\frac1N\#\{1\le n\le N:X_n(f)\in I\}\longrightarrow |I|.
\]
由 Weyl 判别法，这等价于
\[
\frac1N\sum_{n=1}^N e\!\left(hX_n(f)\right)\longrightarrow0
\qquad(h\in\mathbb Z\setminus\{0\}),
\tag{1.3}
\]
其中 \(e(x)=e^{2\pi ix}\)。

### 1.2 三个基本尺度

在后续各节中会反复出现以下三个尺度：

- **Koksma 变差尺度：** 在固定截断高度 \(k\) 的层上，函数 \(\theta\mapsto\{10^{k-1+\theta}\}\) 的总变差为 \(\asymp 10^k\)。仅用旋转序列 \(\{n\alpha\}\) 的偏差 \(D_M(\alpha)\) 时，出现乘积 \(10^kD_M(\alpha)\)。
- **顶侧差分层数：** 若振幅为 \(T=10^{f(n)}\)，把振荡差掉所需级数为
  \[
  J\asymp \log_R T\asymp \frac{f(n)\ln10}{\ln R}.
  \]
  现有二进差分引理允许的预算为 \(2^J=o(\ln R)\)，由此得到 \(f=o(\ln n\ln\ln n)\) 型边界。
- **底侧模数尺度：** 保留 \(g(n)\) 位时模数为 \(m=10^{g(n)}\)（约分后为 \(10^{g}/\gcd(u,10^g)\)），相应的差分级数为
  \[
  J\asymp \log_R m\asymp \frac{g(n)\ln10}{\ln n}.
  \]
  同样的预算 \(2^J=o(\ln R)\) 在 \(g\asymp\ln n\ln\ln n\) 的临界常数处耗尽。

后文命题 8 将把这些尺度写成严格的适用范围陈述；它们是方法边界，不是对问题本身的不可能性定理。

---

## 2. 猜想与主要开放问题

### 2.1 猜想 A：精确幂次窗口

**猜想 A.** 对每个固定 \(0<\beta<1\)，令
\[
f(n)=\lfloor n^\beta\rfloor.
\]
则 \(X_n(f)\) 在 \([0,1)\) 上均匀分布；特别地，\(f(n)=\lfloor\sqrt n\rfloor\) 时均匀分布。

这里 **floor 是实质性的**。命题 7(i)–(ii) 将证明：若允许依赖轨道的 \(O(1)\) 扰动，则可以把序列强制避开一个正测度区间；因此 A 的“任意 \(O(1)\) 扰动版本”是假的。A 的精确 floor 陈述目前仍开放。已有结果中，底侧边界不触及 A，因为 A 的 \(g(n)=L_n-\lfloor n^\beta\rfloor\asymp\alpha n\)；顶侧确定性边界也只覆盖 \(f=o(\ln n\ln\ln n)\)（以及 \(\ln n\ln\ln n\) 的某些常数倍），远小于 \(n^\beta\)。对几乎处处 \(\alpha\)，A 已由定理 1 完全解决，但这不能用来说明固定的 \(\alpha=\log_{10}11\)。

### 2.2 猜想 B、B′ 与 C

**猜想 B（字面版，已否定）.** 对每个 \(0<\beta<\alpha\)，每个满足 \(f(n)=\beta n+O(1)\) 的窗口 \(f\) 都给出均匀分布。

这个字面陈述是假的：命题 7(i)–(ii) 给出 \(f(n)=\lfloor\beta n\rfloor+c_n\)、\(c_n\in\{0,1\}\)，使得 \(X_n(f)\) 避开正测度区间。原因不是 \(\beta n+O(1)\) 的渐近主项，而是 \(O(1)\) 扰动可以逐项选择，且每次选择只需乘上 \(10\) 就能把落在 \([1/100,1/10)\) 的数移出该区间。若要求 \(f(n)=\lfloor\beta n\rfloor+C\) 中的 \(C\) 是固定整数，则逐项选择被排除。

**猜想 B′.** 对每个固定 \(0<\beta<\alpha\) 与每个固定整数 \(C\)，令
\[
f(n)=\lfloor\beta n\rfloor+C.
\]
则 \(X_n(f)\) 在 \([0,1)\) 上均匀分布；这里只需删去有限多个使 \(f(n)<0\) 或不可容许的下标。为简便，记 \(B'(\beta)\) 为 B′ 在参数 \(\beta\) 下、对全部固定整数 \(C\) 的断言。

**猜想 C.** 令 \(f(n)=L_n-n\)。则
\[
X_n(f)=\{1.1^n\}
\]
在 \([0,1)\) 上均匀分布。甚至 \(\{1.1^n\}\) 是否稠密也未知。更一般地，对有理底数 \(p/q\)（\(p>q\ge1\)），除整数底数外，均匀性均未知；对 \((3/2)^n\) 连稠密性也未解决。

**与 C 的关系.** 在 B′ 中取 \(\beta=\alpha-1\)、\(C=1\)，有
\[
f(n)=\lfloor(\alpha-1)n\rfloor+1
    =\lfloor\alpha n\rfloor-n+1
    =L_n-n,
\]
所以 \(B'(\alpha-1)\) 的 \(C=1\) 情形就是 C；特别地，若 B′ 对全部固定整数 \(C\) 成立，则 C 成立。另有一个更强的单向关系：若仅假设 \(B'(\alpha-1)\) 的 \(C=0\) 情形（即 \(f_0(n)=L_n-n-1\)）均匀，则因 \(y\mapsto\{10y\}\) 保持 Lebesgue 测度，\(X_n(f_0+1)=\{10X_n(f_0)\}\) 也均匀，仍得到 C。故
\[
B'(\alpha-1)\Longrightarrow C.
\tag{2.1}
\]
反方向未知。C 只给出 \(y_n=\{1.1^n\}\) 的边际分布，不控制首位数字与 \(y_n\) 的联合分布；因而不能由 C 反推 \(B'(\alpha-1)\)。抽象地，取任意均匀序列 \(y_n\) 并令 \(x_n=y_n/10\)，则 \(y_n=\{10x_n\}\) 均匀，而 \(x_n\in[0,0.1)\) 不均匀。A 与 B′、C 的窗口长度分别为 \(n^\beta\) 与线性量级，目前没有已知的互相归约。

**关于固定平移.** 对整数 \(c\ge0\)，
\[
X_n(f+c)=\{10^cX_n(f)\}.
\tag{2.2}
\]
因为乘以 \(10^c\) 只改变小数点的位置，不改变小数部分。因此加固定非负常数不影响均匀性。负平移一般不受此保护：映射 \(y\mapsto\{y/10\}\) 把 Lebesgue 测度推到 \([0,0.1)\) 上的均匀测度，而非 Lebesgue 测度。C 与 \(f_0+1\) 的上述关系正是利用正向平移。

### 2.3 预给定窗口问题（PWE）

原表述把所有可容许窗口都纳入。设
\[
W_n(s(n),\ell(n))
\]
为 \(11^n\) 的第 \(s(n)\) 位到第 \(s(n)+\ell(n)-1\) 位（从左到右编号），其中 \(1\le s(n)\le L_n\)、\(\ell(n)\to\infty\)，并要求窗口小数在 \([0,1)\) 上均匀。该原始陈述是假的：取 \(s(n)=1\)、\(\ell(n)=L_n\)，即取整个数，等价于 \(f(n)=0\)；此时
\[
X_n(f)=\{10^{-1+\{n\alpha\}}\}\in[0.1,1),
\]
不可能在 \([0,1)\) 上均匀。命题 7(i) 的逐项有界扰动还表明：如果只要求窗口“可计算”或可用 \(\alpha,n\) 的闭式表达，而不对窗口的结构类作限制，则均匀性仍可被人为破坏。

因此 PWE 的原始形式应视为已被否定；修订版必须同时做到：

1. 要求保留长度与删去长度都趋于无穷，即 \(f(n)\to\infty\) 且 \(g(n)\to\infty\)；
2. 指定一个独立于轨道的结构类，例如周期、多频、慢分段或有限状态类；
3. 排除逐项根据轨道数字选择的有界扰动；
4. 对指定结构类证明联合分布，而不能只证明每条轨迹的边际分布。

满足这些条件的、足以覆盖 A/B′/C 的 PWE 修订版目前不存在。命题 7 说明，单纯用“可计算性”不足以刻画可行的结构类。

### 2.4 固定 \(\alpha\) 的另外两个定量问题

**顶侧目标：超越 \(\ln n\ln\ln n\).** 定理 3 的条件 (L) 覆盖所有 \(f=o(\ln n\ln\ln n)\) 的非降窗口。一个具体目标是证明
\[
f(n)=\lfloor(\ln n)^{3/2}\rfloor
\quad\text{或更一般地}\quad
f(n)=o\bigl((\ln n)^{3/2}\bigr)
\]
时 \(X_n(f)\) 均匀。此时差分级数须达到 \(J\asymp(\ln R)^{1/2}\)，而现有递归只允许 \(2^J=o(\ln R)\)。这是方法上的实质缺口；见命题 8(b)。

**底侧零余量临界.** 令
\[
c_*:=\frac1{\ln2\,\ln10}=0.6266\ldots,\qquad
C_*:=\frac{\ln10}{\ln2}=3.3219\ldots .
\]
定理 4 的条件 (U) 覆盖 \(g=o(\ln n\ln\ln n)\)，以及
\[
g(n)\le\frac{\ln n}{\ln10}\bigl(\log_2\ln n-w(n)\bigr),
\qquad w(n)\to\infty,
\]
其中 \(w\) 可任意慢。它不覆盖自然对数形式的临界主项
\[
g(n)=c_*\ln n\ln\ln n.
\]
其十进制主项为 \(g(n)=C_*\log_{10}n\log_{10}\log_{10}n\)；更精确地，后者等于
\[
c_*\ln n(\ln\ln n-\ln\ln10),
\]
与前者相差 \(O(\ln n)\)。在自然对数临界主项处，(U) 的左端为 \(0\)；在十进制主项处，(U) 的左端等于常数 \(\ln\ln10/\ln2>0\)，仍不趋于无穷。因此两个临界主项都不被 (U) 覆盖。要越过这一尺度，需要更强的短指数和估计或对 \(10^K\) 的 \(2\)-进、\(5\)-进结构作更精细的利用。能否达到十进制临界常数 \(C_*\) 目前开放。即使达到，也只改进底侧边界，不触及 A/B′/C。

**显式无理数测度.** 定理 5 给出 \(\mu(\log_{10}11)\le K_4+1\) 与阈值 \(1/(K_4\ln10)\)，其中
\[
K_4=8550\,\frac{(\ln11)(\ln10)}{(\ln2)^2}
=98256.4553878043\ldots .
\]
把 \(\mu\) 降到 \(<1000\) 或个位数需要针对 \((\ln11,\ln10)\) 的更强线性型下界。它改进定理 5 的显式阈值，但不解决 A/B′/C。

---

## 3. \(\alpha\) 几乎处处变化时的完整分类

本节所有积分均对 \(\alpha\in[0,1)\) 的 Lebesgue 测度。这里的 \(\alpha\) 是参数，不是固定的 \(\log_{10}11\)；公式 (1.1) 中的 \(n\alpha\) 可以看作定义在 \(\alpha\) 上的函数。

### 3.1 固定窗口的充要条件

**定理 1（几乎处处分类）.** 固定任意函数 \(f:\mathbb N\to\mathbb Z_{\ge0}\)。则对 Lebesgue-几乎处处的 \(\alpha\in[0,1)\)，以下两条等价：

1. \(X_n(f)\) 在 \([0,1)\) 上均匀分布；
2. \(f(n)\) 按自然密度趋于无穷，即
   \[
   \forall K\ge0,\qquad
   \#\{1\le n\le N:f(n)\le K\}=o(N).
   \tag{3.1}
   \]

条件 (3.1) 等价于
\[
\frac1N\sum_{n=1}^N 10^{-f(n)}\longrightarrow0.
\tag{3.2}
\]
更定量地，若 (3.1) 成立，则对每个 \(\varepsilon>0\)，几乎处处的 \(\alpha\) 满足
\[
D_N(f,\alpha)
\ll_{\alpha,f,\varepsilon}
\frac{\ln^{3+\varepsilon}(2N)}{\sqrt N}
+\frac1N\sum_{n=1}^N 10^{-f(n)}.
\tag{3.3}
\]

**量词说明.** 定理 1 是对每个预先固定、与积分变量无关的 \(f\) 陈述的。例外集可以依赖 \(f\)。不能把 \(f\) 取成 \(f_\alpha\)，也不能让 \(f\) 随 \(N\) 变化。若要把公式定义解释为实际十进制截断，另行要求 \(f\) 最终可容许；定理 1 本身不要求单调、增长、层长或除数条件。

**推论.** 对每个固定 \(C>0\)，窗口 \(f(n)=\lfloor(\ln n)^C\rfloor\) 对几乎处处的 \(\alpha\) 均匀；任意慢的发散 \(f(n)\to\infty\) 以及仅在零密度子集返回有界区域的非单调窗口也都被覆盖。例如，令 \(f(n)=0\) 当 \(n\) 为完全平方数、否则 \(f(n)=\lfloor\ln\ln(n+3)\rfloor\)，则 (3.1) 成立，故对几乎处处的 \(\alpha\) 均匀。

**限制.** 定理 1 没有使用 \(\alpha_0=\log_{10}11\) 的任何算术或丢番图信息，也没有给出 \(\alpha_0\) 不在零测例外集内的理由。因此它不解决 A、B′、C 的固定 \(\alpha\) 版本。特别地，对所有固定 \(C>0\) 的 \((\ln n)^C\) 的覆盖是几乎处处结论，不能替代定理 3 的固定 \(\alpha\) 边界。

### 3.2 多个参数共用一个满测集

**定理 2（同时性、层平均与结构推论）.** 存在一个满测集 \(\Omega\subset[0,1)\)，使得对每个 \(\theta\in\Omega\) 和每个整数 \(m\)，取 \(\alpha=\theta+m\) 后，下列各条对相应的固定参数同时成立。若 \(C<0\)，删去有限多个使 \(f(n)<0\) 或不可容许的下标；这不影响均匀性。

1. 对每个固定 \(0<\beta<1\) 与 \(C\in\mathbb Z\)，窗口
   \[
   f(n)=\lfloor n^\beta\rfloor+C
   \]
   均匀，且对每个 \(\varepsilon>0\)，
   \[
   D_N(f,\alpha)\ll_{\alpha,\beta,C,\varepsilon}N^{-1/2+\varepsilon}.
   \tag{3.4}
   \]
2. 对每个固定 \(\gamma>0\) 与 \(C\in\mathbb Z\)，线性窗口
   \[
   f(n)=\lfloor\gamma n\rfloor+C
   \]
   均匀，且对每个 \(\varepsilon>0\)，
   \[
   D_N(f,\alpha)\ll_{\alpha,\gamma,C,\varepsilon}N^{-1/2+\varepsilon}.
   \tag{3.5}
   \]
   若要把公式定义解释为实际截断，只需该窗口最终可容许；例如取 \(\alpha>1\) 作为 \(\theta\) 的代表元且 \(\gamma<\alpha\) 即可。对几乎处处的 \(\alpha>1\)，所有固定的 \(\gamma<\alpha\) 与 \(C\) 同时成立。
3. **层平均二阶矩（B1 的几乎处处版本）.** 固定 \(0<\beta<1\)、\(h\ne0\)。对 \(f(n)=\lfloor n^\beta\rfloor\)，令
   \[
   I_{k,N}:=\{n\le N:f(n)=k\},\qquad L_{k,N}:=|I_{k,N}|,
   \]
   \[
   A_{k,N}(h):=\frac1{L_{k,N}}\sum_{n\in I_{k,N}}e(hX_n)
   \qquad(L_{k,N}>0).
   \]
   则对每个 \(\varepsilon>0\)，几乎处处的 \(\alpha\) 满足
   \[
   \sum_{k\ge0}L_{k,N}|A_{k,N}(h)|^2
   \ll_{\alpha,\beta,h,\varepsilon}N^{\beta+2\varepsilon}.
   \tag{3.6}
   \]
   取 \(2\varepsilon<1-\beta\)，右端为 \(o(N)\)。
4. **分段常值窗口的结构推论.** 固定 \(\delta>0\)。对除有限多个初始块外的每个二进块 \(Q=[M,2M)\)（\(M=2^j\)），设窗口在 \(Q\) 上分段常值，由至多 \(O(M^{1-\delta})\) 个连续常值段组成，且每段的截断高度在 \([(\ln M)^2,3M]\) 内。则对每个 \(\theta\in\Omega\)、每个整数 \(m\)，由这些块上任意分段常值选择拼成的全局窗口均匀，且偏差趋于 \(0\)；每个块上的选择甚至可以依赖 \(\alpha\)。这里不需要对各块上的窗口族取并集，只需对组成它们的常值段取并集。若要求实际十进制截断，只需各段满足可容许性。高度上界 \(3M\) 的选取对 \(\alpha_0\) 的可容许窗口是自动的；但本推论的均匀性结论仍只对 \(\theta\in\Omega\)（及整数平移）成立，并不声称 \(\alpha_0\in\Omega\)。

定理 2 中的常数与起始尺度可以依赖具体参数 \(\alpha,\beta,\gamma,C,\varepsilon\)；当 \(\beta\to0\) 或 \(\gamma\to0\) 时，起始尺度可能极快地增长。定理 2 的满测集 \(\Omega\) 与 \(\beta,\gamma,C\) 无关，但仍可能漏掉指定的 \(\alpha_0=\log_{10}11\)。证明没有使用 \(11/10\) 的算术结构，因此不能从定理 2 推出 C 或固定 \(\alpha\) 的 A、B′。

---

## 4. 固定 \(\alpha\) 的确定性边界

### 4.1 高位侧边界

设 \(\tau\ge1\)、\(c>0\)。称 \(\alpha\) 满足**有限型条件 (D)**，若
\[
\|q\alpha\|\ge c\,q^{-\tau}\qquad(q\ge1).
\tag{4.1}
\]
对 \(\alpha=\log_{10}11\)，Baker 的线性型理论给出某个有限的 \(\tau\)；使用 Gouillon 的显式线性型下界可以取 \(\tau=K_4\)，见定理 5。

**定理 3（高位侧，条件 (L)）.** 设 \(\alpha\) 满足 (D)。设 \(f:\mathbb N\to\mathbb Z_{\ge0}\) 非降、\(f(n)\to\infty\)、最终可容许，且
\[
\log_2\ln n-\frac{(1+\tau)f(n)\ln10}{\ln n}\longrightarrow+\infty.
\tag{L}
\]
则 \(X_n(f)\) 在 \([0,1)\) 上均匀分布。

所有满足 \(f=o(\ln n\ln\ln n)\) 的非降窗口都满足 (L)，故定理 3 覆盖所有 \(f=o(\ln n\ln\ln n)\) 的非降窗口；事实上 (L) 还允许 \(f\) 达到 \(\ln n\ln\ln n\) 的某个常数倍。特别地，对任意固定 \(C>0\)，它覆盖
\[
f(n)=\lfloor C\ln n\rfloor,\qquad
f(n)=\lfloor\log_{10}n\rfloor,\qquad
f(n)=\lfloor\ln n\rfloor,
\]
只要 \(f(n)\to\infty\) 且最终可容许。对 \(\alpha=\log_{10}11\)，定理 5 给出 \(\tau=K_4\) 的显式版本。

### 4.2 低位侧边界

**定理 4（低位侧，条件 (U)）.** 设 \(\alpha=\log_{10}11\)，\(f=L_n-g\)，其中 \(g:\mathbb N\to\mathbb Z_{\ge0}\) 非降、\(g(n)\to\infty\)，且 \(f\) 最终可容许。若
\[
\log_2\ln n-\frac{g(n)\ln10}{\ln n}\longrightarrow+\infty,
\tag{U}
\]
则 \(X_n(f)\) 在 \([0,1)\) 上均匀分布。定理 4 不需要 (D)。

条件 (U) 覆盖 \(g=o(\ln n\ln\ln n)\)，也覆盖更强的近临界带
\[
g(n)\le\frac{\ln n}{\ln10}\bigl(\log_2\ln n-w(n)\bigr),
\qquad w(n)\to\infty,
\tag{4.2}
\]
其中 \(w\) 可任意慢，例如 \(w(n)=\sqrt{\ln\ln\ln n}\)。它不覆盖零余量的
\[
g(n)=c_*\ln n\ln\ln n,
\qquad
c_*=\frac1{\ln2\,\ln10}=0.6266\ldots ;
\tag{4.3}
\]
其十进制主项为 \(g(n)=C_*\log_{10}n\log_{10}\log_{10}n\)，其中 \(C_*=\ln10/\ln2=3.3219\ldots\)；更精确地，该式等于 \(c_*\ln n(\ln\ln n-\ln\ln10)\)，与 (4.3) 相差 \(O(\ln n)\)。当 \(g\) 取 (4.3) 时，(U) 的左端为 \(0\)；当 \(g\) 取十进制主项时，(U) 的左端为常数 \(\ln\ln10/\ln2>0\)，仍不趋于无穷。故 (U) 不覆盖这两个临界主项。定理 4 只处理底侧 \(g\) 很小、即接近于完整十进制数的情形；A、B′、C 的 \(g\) 都是线性量级，故不满足 (U)。

### 4.3 显式无理数测度与完全显式阈值

对无理数 \(\alpha\)，记
\[
\mu(\alpha):=\sup\bigl\{\nu>0:\ |\alpha-p/q|<q^{-\nu}
\text{ 有无穷多组整数 }p,q,\ q\ge1\bigr\}.
\]

**定理 5（Koksma 带与显式阈值）.** 设 \(0<\delta\le1\)，并设
\[
D_M(\alpha)\le C_\delta M^{-\delta}\qquad(M\ge1).
\tag{4.4}
\]
若 \(f:\mathbb N\to\mathbb Z_{\ge0}\) 非降、\(f(n)\to\infty\)、最终可容许，且
\[
\limsup_{n\to\infty}\frac{f(n)}{\ln n}<\frac{\delta}{\ln10},
\tag{4.5}
\]
则 \(X_n(f)\) 在 \([0,1)\) 上均匀分布。

对 \(\alpha_0=\log_{10}11\)，有
\[
\left|\log_{10}11-\frac pq\right|\ge c\,q^{-(K_4+1)}
\qquad(q\ge1),
\tag{4.6}
\]
其中
\[
K_4:=8550\,\frac{(\ln11)(\ln10)}{(\ln2)^2}
=98256.4553878043\ldots,
\tag{4.7}
\]
\(c=e^{-(265\ln2)K_4}/\ln10\)。因此
\[
\mu(\log_{10}11)\le K_4+1=98257.4553878043\ldots,
\tag{4.8}
\]
并且对每个 \(\varepsilon>0\)，
\[
D_N(\alpha_0)\ll_\varepsilon N^{-1/K_4+\varepsilon}.
\tag{4.9}
\]
于是，只要 \(f\) 非降、\(f(n)\to\infty\)、最终可容许，且
\[
\limsup_{n\to\infty}\frac{f(n)}{\ln n}
<\frac1{K_4\ln10}
=4.4200096593\ldots\times10^{-6},
\tag{4.10}
\]
就有 \(X_n(f)\) 均匀分布。特别地，\(f=\lfloor\varepsilon\ln n\rfloor\) 对每个
\(\varepsilon<4.4200096593\ldots\times10^{-6}\) 都给出均匀分布。

阈值 (4.10) 比定理 3 的定性边界 \(f=o(\ln n\ln\ln n)\) 弱得多，但它是完全显式的；两者服务于不同目的。

---

## 5. 短指数和常数

以下结果来自对 Vandehey 短和估计中递推常数的压缩。它本身是技术性估计，但它是低位侧及更精细层长估计的基础，故单独列出。

令
\[
a_k:=\frac1{2^{k+2}-2},\qquad
C_{P,x}:=\prod_{p\in\{2,5\}}\frac{p^x}{p^x-1}\quad(x>0).
\]
定义 \(A_0=1\)、\(B_0=40\)，并对 \(k\ge1\) 递推
\[
A_k^2=160(A_{k-1}+B_{k-1})C_{P,a_{k-1}}
      +20+80A_{k-1}C_{P,1+a_{k-1}},
\tag{5.1}
\]
\[
B_k^2=2^{1+a_{k-1}}B_{k-1}\cdot40\cdot10^{a_{k-1}}C_{P,1-a_{k-1}}.
\tag{5.2}
\]

**定理 6（短和常数）.** (i) 对每个 \(k\ge1\)，
\[
A_k\le143.5\cdot4^k,\qquad
B_k\le2209.7254\ldots<2210,
\tag{5.3}
\]
且
\[
A_k+B_k\le144\cdot4^k.
\tag{5.4}
\]
(ii) 因此，在 Vandehey 的短和估计（基 \(b=11\)、素因子集 \(P=\{2,5\}\)）中可取
\[
C_1=144,\qquad C_2=4.
\tag{5.5}
\]
具体地，设 \(m=2^a5^d>40\)、\((A,m)=1\)、\(k\ge1\)，并记
\[
c_0=-1.170949606871\ldots .
\]
若
\[
m^{1/(k+c_0+2)}\le N\le m^{1/(k+c_0+1)},
\tag{5.6}
\]
则
\[
\left|\sum_{n=1}^N e\!\left(\frac{A11^n}{m}\right)\right|
\le144\cdot4^k\,
N^{\,1-2^{-(k+3)}}(1+\log m)^{2^{-k}}.
\tag{5.7}
\]

定理 6 的证明只处理常数 (5.3)–(5.4)；从短和估计到递推 (5.1)–(5.2) 的归约引用 Vandehey 的原始定理。这里列出的整数上界均向外取整。

---

## 6. 反例与结构关系

**命题 7（有界扰动与结构关系）.** 以下陈述成立。

1. **有界扰动引理.** 设 \(f_0:\mathbb N\to\mathbb Z_{\ge0}\) 最终可容许，且
   \[
   f_0(n)\le L_n-2
   \]
   对充分大 \(n\) 成立。令
   \[
   y_n:=X_n(f_0),\qquad E:=[1/100,1/10),\qquad
   c_n:=\mathbf 1_E(y_n),
   \]
   并对有限多个不满足余量条件的 \(n\) 取 \(c_n=0\)。定义
   \[
   f(n):=f_0(n)+c_n.
   \]
   则 \(f\) 最终可容许，并且
   \[
   X_n(f)\notin E\qquad\text{对所有充分大的 }n.
   \tag{6.1}
   \]
   因此 \(X_n(f)\) 不可能均匀分布。
2. **字面 B 为假.** 对任意 \(0<\beta<\alpha\)，取 \(f_0(n)=\lfloor\beta n\rfloor\)。则 \(f_0(n)\le L_n-2\) 对充分大 \(n\) 成立，命题 7(1) 给出
   \[
   f(n)=\lfloor\beta n\rfloor+c_n=\beta n+O(1)
   \]
   使 \(X_n(f)\) 不均匀。故 B 的字面版为假。
3. **A 不能放宽为任意 \(O(1)\) 扰动.** 对 \(f_0(n)=\lfloor n^\beta\rfloor\) 同样有 \(f_0(n)\le L_n-2\) 最终成立，故 \(f=f_0+c_n\) 满足
   \[
   |f(n)-n^\beta|\le1
   \]
   但 \(X_n(f)\) 不均匀。A 必须坚持精确的 floor 陈述。
4. **PWE 原始形式为假.** 取 \(s(n)=1\)、\(\ell(n)=L_n\)，则窗口为整个 \(11^n\)，等价于 \(f(n)=0\)；此时 \(X_n(f)\in[0.1,1)\)，不均匀。另一方面，有界扰动 \(c_n\) 可由 \(\alpha,n\) 与轨道数字计算；因此仅要求“可计算”或“不显式读取运行结果”不足以定义可行的 PWE 结构类。
5. **\(B'(\alpha-1)\Rightarrow C\)，反向未知.** 若 \(B'(\alpha-1)\) 对全部固定整数 \(C\) 成立，则取 \(C=1\) 即得 C；更强地，若 \(f_0=L_n-n-1\) 均匀，则由 \(y\mapsto\{10y\}\) 保持 Lebesgue 测度得 C。反向未知：C 只控制 \(y_n=\{1.1^n\}\) 的边际分布，不控制首位数字与 \(y_n\) 的联合分布。抽象地，取任意均匀序列 \(y_n\) 并令 \(x_n=y_n/10\)，则 \(y_n=\{10x_n\}\) 均匀而 \(x_n\in[0,0.1)\) 不均匀；这只说明仅凭边际均匀性不能推出均匀的提升，并不能判定实际序列的反向命题。
6. **固定平移.** 对整数 \(c\ge0\)，有
   \[
   X_n(f+c)=\{10^cX_n(f)\}.
   \tag{6.2}
   \]
   因此加固定非负常数不改变均匀性。负平移没有这种不变性。
7. **固定 \(f\) 的非均匀例子.** 取 \(f(n)=0\)，则 \(X_n\in[0.1,1)\)，不均匀。取 \(f(n)=L_n-k\)（固定 \(k\ge1\)），则
   \[
   X_n(f)=\{11^n/10^k\},
   \]
   而 \(11^n\bmod 10^k\) 是周期序列，故 \(X_n(f)\) 仅取有限多个值，不均匀。这说明固定窗口的均匀性确实依赖窗口趋于无穷。
8. **A 与 B′ 无已知归约.** A 的窗口长度为 \(n^\beta\)，B′ 的窗口长度为线性；两者没有已知的互相推导。B′ 的全称版包含 C，因此不能用 B′ 的全称版作为“绕开 C”的途径。

---

## 7. 现有方法的适用范围

下面的命题只陈述本文所用方法的精确范围；它不是说这些问题在任何方法下都不可能解决。

**命题 8（方法边界）.** (a) 对 \(k\ge1\)，函数 \(h_k(\theta):=\{10^{k-1+\theta}\}\) 在 \([0,1]\) 上的总变差为 \(\asymp10^k\)，且其 Haar 平均 \(b_k=\int_0^1h_k\) 满足 \(|b_k-1/2|\ll10^{-k}\)。因此 Koksma 不等式在单个 \(k\)-层上只给出
\[
\left|\frac1M\sum_{n\in I}h_k(\{n\alpha\})-\frac12\right|
\ll 10^kD_M(\alpha)+10^{-k}.
\tag{7.1}
\]
(b) 定理 3 的实指数和估计需要
\[
J\asymp\log_R(10^{f}),\qquad 2^J=o(\ln R).
\tag{7.2}
\]
因此它覆盖 \(f=o(\ln n\ln\ln n)\)；若要达到 \(f=(\ln n)^{3/2}\)，则
\[
J\asymp\frac{f\ln10}{\ln R}\asymp(\ln R)^{1/2},
\tag{7.3}
\]
远超 \(2^J=o(\ln R)\) 所允许的 \(J\lesssim\log_2\ln R\)。这正是 2.4 节所述 \((\ln n)^{3/2}\) 目标的定量障碍。
(c) 定理 4 中 \(J\asymp\log_R m\asymp g\ln10/\ln n\)，预算仍为 \(2^J=o(\ln R)\)；在零余量 \(g=c_*\ln n\ln\ln n\) 处，\(\log_2\ln R-\log_R m\) 的余量为 \(0\)，递归失效。在 \(g\asymp n\)（A、B′、C 的尺度）时，\(J\asymp n/\ln n\)，且在 \(n\asymp N\) 处模数 \(m=10^g\) 满足 \(\ln m\gg\ln n\)，完整周期与短段估计均失效。
(d) 定理 1 与定理 2 的例外集都是零测集；它们没有给出指定 \(\alpha_0=\log_{10}11\) 属于好集合的判据。固定 \(\alpha=\alpha_0\) 时的 A、B′、C 不在这些结论之内。

---

## 8. 状态总表

| 问题 | 当前状态 |
|---|---|
| 固定窗口 \(f\)，\(\alpha\) 几乎处处：均匀的充要条件 | 已解决，见定理 1 |
| 所有固定幂次窗口与线性窗口共用一个满测集 | 已解决，见定理 2 |
| 幂次窗口的 B1 层平均，\(\alpha\) 几乎处处 | 已解决，见定理 2(3) |
| 分段常值窗口的结构类，\(\alpha\) 几乎处处 | 已解决，见定理 2(4) |
| 固定 \(\alpha=\log_{10}11\) 的高位侧边界 | 已证到 \(f=o(\ln n\ln\ln n)\)，见定理 3 |
| 固定 \(\alpha=\log_{10}11\) 的 \((\ln n)^{3/2}\) 目标 | 未解决；现有差分预算不足 |
| 固定 \(\alpha=\log_{10}11\) 的低位侧边界 | 已证到 \(g=o(\ln n\ln\ln n)\) 及任意慢余项，见定理 4 |
| 底侧临界常数 \(C_*\) | 未解决；现有递归在临界处失效 |
| 显式无理数测度与显式阈值 | 已证，见定理 5 |
| 短和常数 \(C_1=144,C_2=4\) | 已证，见定理 6 |
| 猜想 A（固定 \(\alpha\)） | 未解决 |
| 猜想 B 的字面版 | 已否定，见命题 7 |
| 猜想 B′（固定 \(\alpha\)） | 未解决 |
| 猜想 C，即 \(\{1.1^n\}\) 的均匀分布 | 未解决；稠密性也未知 |
| \(\{1.1^n\}\) 的极限点 | 无限多极限点是经典结果；稠密性与均匀性未知 |
| PWE 原始形式 | 已否定；修订版未定 |

固定 \(\alpha=\log_{10}11\) 的三个核心问题 A、B′、C 均未解决。定理 1、2 解决的是“几乎所有 \(\alpha\)”这一度量方向；定理 3、4、5 解决的是固定 \(\alpha\) 的对数尺度边界。两者不可互相替代。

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
10. T. Vijayaraghavan, *On the fractional parts of the powers of a number (I)*, J. London Math. Soc. **15** (1940), 159–160.
11. K. Mahler, *On the fractional parts of the powers of a rational number (II)*, Mathematika **4** (1957), 122–124.
