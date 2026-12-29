# \(11^n\) 十进制截断族的均匀性：定义、结果与猜想（洁净版）

## 1. 定义

设
\[
\alpha=\log_{10}11,\qquad L_n=\lfloor n\alpha\rfloor+1,\qquad \theta_n=\{n\alpha\}.
\]
这里 \(L_n\) 是 \(11^n\) 的十进制位数；由 \(\alpha\) 无理，\(\{n\alpha\}\) 在 \([0,1)\) 上均匀分布（Weyl 定理）。

对整数函数 \(f:\mathbb N\to\mathbb Z\)，若
\[
0\le f(n)\le L_n-1,
\]
定义
\[
X_n(f):=\frac{11^n\bmod 10^{\,L_n-f(n)}}{10^{\,L_n-f(n)}}\in[0,1),
\]
即：扔掉 \(11^n\) 的最高 \(f(n)\) 位，取剩余的后 \(L_n-f(n)\) 位，前面加 \(0.\)。

等价地，
\[
\boxed{\;X_n(f)=\left\{10^{\,\theta_n+f(n)-1}\right\}.\;}
\]

两个特例：
\[
f(n)\equiv0 \quad\Rightarrow\quad X_n=10^{\theta_n-1}\in[0.1,1),
\]
\[
f(n)=L_n-n \quad\Rightarrow\quad X_n=\frac{11^n\bmod10^n}{10^n}=\{1.1^n\}.
\]

下文所有渐近结论均忽略有限多个初始项；在这些位置可把 \(f\) 改成任意可容许值（例如 \(0\)）。

---

## 2. 已证结果

### 2.1 固定 \(c\)

若 \(f(n)\equiv c\)：

- \(c=0\)：极限密度 \(1/(x\ln10)\)（\(x\in[0.1,1)\)，Benford 型），不均匀；
- \(c\ge1\)：
  \[
  X_n=\{10^{\theta_n+c-1}\}
  \]
  的极限密度为
  \[
  g_c(y)=\frac1{\ln10}\sum_{m=10^{c-1}}^{10^c-1}\frac1{m+y},\qquad 0<y<1,
  \]
  严格递减，故不均匀。

证明：由 \(\theta_n\) 均匀直接取 pushforward。

### 2.2 上边缘

设整数函数 \(g:\mathbb N\to\mathbb Z_{\ge1}\) 非降，\(g(n)\to\infty\)，且对充分大的 \(n\) 有 \(g(n)\le L_n\)。令
\[
I_k=\{n:g(n)=k\}=[a_k,b_k),\qquad M_k=b_k-a_k
\]
（仅对非空层定义），其中 \(T_k=\operatorname{ord}_{10^k}(11)\)。若对所有充分大的 \(k\)（此时层非空）有
\[
\frac{M_k}{T_k}\to\infty,
\]
则取 \(f(n)=L_n-g(n)\) 时，\(X_n(f)\) 均匀分布。

由非降性有 \(a_k\ge M_{k-1}\)；对 \(k\ge4\) 有 \(T_k=10T_{k-1}\)（\(T_2=10,T_3=50\)，有限的 \(k=3\) 不影响极限），故 \(a_k/T_k\to\infty\)，从而当前层前缀的未满周期贡献 \(O(T_k/N)\to0\)。

具体可取
\[
g(n)=\lfloor\log_{10}\log_{10}n\rfloor
\]
（小 \(n\) 处修成 \(g\ge1\)）。此时
\[
X_n(f)=\frac{11^n\bmod10^{g(n)}}{10^{g(n)}}.
\]
要点：

- \(k\ge3\) 时 \(T_k=10^{k-1}/2\)，且 \(11^n\bmod10^k\) 的幂集为
  \[
  \{r\equiv1\pmod5,\ r\equiv1\text{ 或 }3\pmod8\}
  =\{r\equiv1\text{ 或 }11\pmod{40}\},
  \]
  缩放后是间距 \(O(10^{-k})\) 的格点（归一化区间计数误差 \(O(10^{-k})\)）；
- 层长 \(M_k\) 极大，完整块误差 \(O(T_k/M_k)+O(10^{-k})\to0\)，当前层前缀的未满周期贡献 \(O(T_k/N)\to0\)。

加强例子：
\[
g(n)=\lfloor\log_{10}n-\log_{10}\log_{10}n\rfloor
\]
也满足 \(M_k\asymp k10^k\gg T_k\)，可证均匀。

### 2.3 下边缘

存在 \(\varepsilon_0>0\)，当 \(0<\varepsilon<\varepsilon_0\) 时，
\[
f(n)=\lfloor\varepsilon\log n\rfloor
\]
给出均匀分布；更慢的 \(f(n)=\lfloor\log\log n\rfloor\) 也均匀。

证明思路：在层 \(f(n)=k\) 上，
\[
X_n=\{10^{\theta_n+k-1}\}.
\]
区间指示函数的 Haar 平均为 \(|I|+O(10^{-k})\)，总变差 \(O(10^k)\)。完整层块误差
\[
O(10^kD_{M_k}(\alpha))+O(10^{-k}),
\]
\(\alpha=\log_{10}11\) 由 Baker 线性型理论有有限无理数测度，故存在 \(\delta>0\) 使 \(D_M(\alpha)\ll M^{-\delta}\)；不妨取 \(0<\delta<1\)。取 \(f=\lfloor\varepsilon\log n\rfloor\) 时 \(M_k\asymp e^{k/\varepsilon}\)，\(\varepsilon<\delta/\ln10\) 即可。当前前缀长度 \(L\le N\) 的贡献为
\[
O(10^kN^{-\delta}+N^{-1})\to0;
\]
这里用了 \(10^{f(N)}N^{-\delta}\to0\)，它对 \(f=\lfloor\varepsilon\log n\rfloor\)（\(\varepsilon<\delta/\ln10\)）和 \(f=\lfloor\log\log n\rfloor\) 都成立。本文 \(\log\) 为自然对数。

### 2.4 上确界

由
\[
f(n)\le L_n-1=\lfloor n\alpha\rfloor\le n\alpha
\]
得
\[
\sup\frac{f(n)}n=\alpha=\log_{10}11\approx1.0413927.
\]
上边缘构造满足 \(f(n)/n\to\alpha\)，故可证均匀的序列可逼近该上确界。

### 2.5 边界非均匀

- \(f\equiv c\) 固定：见 2.1，不均匀；
- \(f(n)=L_n-k\)（固定 \(k\ge1\)）：
  \[
  X_n=\frac{11^n\bmod10^k}{10^k},
  \]
  关于 \(n\) 周期，故不均匀；\(k=1\) 时恒为 \(0.1\)。

---

## 3. 猜想与推论

### 3.1 猜想 A（幂函数族）

对每个 \(0<\beta<1\)，
\[
f(n)=\lfloor n^\beta\rfloor
\]
时，\(X_n(f)\) 在 \([0,1)\) 上均匀分布。

### 3.2 猜想 B（线性斜率族）

对每个 \(0<\beta<\alpha\)，
\[
f(n)=\lfloor\beta n\rfloor
\]
时，\(X_n(f)\) 均匀分布。

### 3.3 非负平移的引理与 B ⇒ \(\{1.1^n\}\)

**引理**：若 \(f+c\) 可容许且 \(X_n(f)\) 均匀，则对每个固定整数 \(c\ge0\)，
\[
X_n(f+c)=\{10^cX_n(f)\}
\]
也均匀。（对 A、B 中的 \(f\) 及固定 \(c\ge0\)，充分大 \(n\) 自动可容许。）

**推论**：若猜想 B 对 \(\beta=\alpha-1\) 成立，则取
\[
f_0(n)=\lfloor(\alpha-1)n\rfloor=L_n-n-1,
\]
由 B，\(y_n:=X_n(f_0)\) 均匀；取 \(f=f_0+1=L_n-n\)，由引理
\[
X_n(f)=\{1.1^n\}
\]
也均匀。故 **猜想 B 已经推出 \(\{1.1^n\}\) 的均匀性这一公开问题**。

对猜想 A 同样：固定 \(c\ge0\) 的平移版自动成立且与 A 等价；\(c<0\) 为另一问题。

### 3.4 总猜想（启发式）

对预先给定、定义不读取 \(11^n\) 数字的整数函数 \(f\)，若
\[
f(n)\to\infty,\qquad L_n-f(n)\to\infty,\qquad \frac{f(n)}n\to\beta\in(0,\alpha),
\]
则 \(X_n(f)\) 很可能均匀分布。该陈述尚未形式化。

---

## 4. 目前未决

\[
f=\lfloor\sqrt n\rfloor,\qquad
f=\lfloor n^\beta\rfloor\ (0<\beta<1),\qquad
f=\lfloor\beta n\rfloor\ (0<\beta<\alpha),
\]
\[
f=L_n-n\ \big(\{1.1^n\}\big),
\]
以及边界情形
\[
f=\lfloor\log n\rfloor,\qquad
f=L_n-\lfloor\log_{10}n\rfloor
\]
等。其中 \(\{1.1^n\}\) 的均匀性与稠密性均未见证明。
