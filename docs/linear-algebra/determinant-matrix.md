# 行列式与矩阵
## 二、三阶行列式
### 二阶行列式
> 对于二元线性方程组$\begin{cases}
a_{11}x_1 + a_{12}x_2 = b_1 \\
a_{21}x_1 + a_{22}x_2 = b_2
\end{cases}
\Rightarrow$ 数表 $\begin{matrix}
a_{11} & a_{12} \\
a_{21} & a_{22} 
\end{matrix}
\Rightarrow$ 记为 $\begin{vmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22} 
\end{vmatrix}$

其中$D=\begin{vmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22} 
\end{vmatrix}
=a_{11}a_{22}-a_{12}a_{21}$（即主对角线两元素积$-$副对角线两元素之积）

于是对原方程组，令 $D=\begin{vmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22} 
\end{vmatrix}
\ D_1=\begin{vmatrix}
b_{1} & a_{12} \\
b_{2} & a_{22} 
\end{vmatrix}
\ D_2=\begin{vmatrix}
a_{11} & b_{1} \\
a_{21} & b_{2} 
\end{vmatrix}$，则有$x_1=\frac{D_1}{D}$，$x_2=\frac{D_2}{D}$

几何意义：有$L_1:A_1x+B_1y=C_1$，$L_2:A_2x+B_2y=C_2$，若$\begin{vmatrix}
A_1 & B_1 \\
A_2 & B_2
\end{vmatrix}=0$，则两直线平行.
### 三阶行列式
> 对于三元线性方程组$\begin{cases}
a_{11}x_1 + a_{12}x_2 + a_{13}x_3 = b_1 \\
a_{21}x_1 + a_{22}x_2 + a_{23}x_3= b_2 \\
a_{31}x_1 + a_{32}x_2 + a_{33}x_3= b_3 
\end{cases}
\Rightarrow$ 记为 $\begin{vmatrix}
a_{11} & a_{12} & a_{13}\\
a_{21} & a_{22} & a_{23}\\
a_{31} & a_{32} & a_{33}
\end{vmatrix}$

计算方法：$I$.沙路法，$II$.对角线法则（<font color="blue">核心宗旨：每一项都不同行不同列，主对角线为$+$，副对角线为$-$</font>）<font color="red">仅适用于二、三阶行列式，不可推广</font>

于是对原方程组，令 $D=\begin{vmatrix}
a_{11} & a_{12} & a_{13}\\
a_{21} & a_{22} & a_{23}\\
a_{31} & a_{32} & a_{33}
\end{vmatrix}
\ D_1=\begin{vmatrix}
b_{1} & a_{12} & a_{13}\\
b_{2} & a_{22} & a_{23}\\
b_{3} & a_{32} & a_{33}
\end{vmatrix}
\ D_2=\begin{vmatrix}
a_{11} & b_{1} & a_{13}\\
a_{21} & b_{2} & a_{23}\\
a_{31} & b_{3} & a_{33}
\end{vmatrix}
\ D_3=\begin{vmatrix}
a_{11} & a_{12} & b_{1}\\
a_{21} & a_{22} & b_{2}\\
a_{31} & a_{32} & b_{3}
\end{vmatrix}$，则有$x_1=\frac{D_1}{D}$，$x_2=\frac{D_2}{D}$，$x_3=\frac{D_3}{D}$
## $n$元排列
### 排列与逆序
> 由自然数1,2,$\cdots$,$n$按一定次序排成的数组称为一个$n$元排列，记为$p_1p_2\cdots p_n$

1. *Defination*：
    * **自然次序**：元素从小到大排列.
    * **逆序**：某两个元素先后次序与标准次序不同，则这两个元素组成一个逆序.
    * **逆序数**：逆序的总个数，记为$\tau(p_1p_2\cdots p_n)$<br>
      $E.g.\ \tau(4132)=4$<br>
      逆序数计算方法：考虑数$p_i(i=1,2,\cdots,n)$，如果比$p_i$大且排在$p_i$前面的数有$t_i$个，就说$p_i$的逆序数是$t_i$，每个数的逆序数之和就是这个排列的逆序数.
    * 逆序数为奇(偶)的排列称为**奇(偶)排列**.
    * 仅将一个排列中两数位置互换，称其为一次**对换**，相邻两数对换，称为**相邻对换**.
2. Theorem & Corollary
    * Thm. 进行一次对换改变排列的奇偶性.
    * Cor. 奇(偶)排列编程标准次序要变换奇(偶)次.
    * Cor. $n$个元素的所有排列中奇(偶)排列各占一半($=\frac{n!}{2}$).
## $n$阶行列式
> 设有$n^2$个数$a_{ij}$排成$n$行$n$列，记为：
$$
D=\begin{vmatrix}
    a_{ij}
\end{vmatrix}_n=\det(a_{ij})=\begin{vmatrix}
    a_{11} & a_{12} & \cdots & a_{1n}\\
    a_{21} & a_{22} & \cdots & a_{2n}\\
    \vdots & \vdots & &\vdots\\
    a_{n1} & a_{n2} & \cdots &a_{nn}
\end{vmatrix}
$$

### 定义
$$
D=\begin{vmatrix}
    a_{11} & a_{12} & \cdots & a_{1n}\\
    a_{21} & a_{22} & \cdots & a_{2n}\\
    \vdots & \vdots & &\vdots\\
    a_{n1} & a_{n2} & \cdots &a_{nn}
\end{vmatrix}=\sum_{p_1p_2\cdots p_n}(-1)^{\tau(p_1,p_2,\cdots,p_n)}a_{1p_1}a_{2p_2}\cdots a_{np_n}
$$
每一项可以写成$a_{1p_1}a_{2p_2}\cdots a_{np_n}$，其中$p_1,p_2,\cdots,p_n$是1,2,$\cdots$,$n$的某个排列，当$p_1p_2\cdots p_n$为偶(奇)排列时，取正(负).
### 特殊行列式的计算
   * 主对角线行列式：$$
   \begin{vmatrix}
    a_{11} & 0 & \cdots & 0\\
    0 & a_{22} & \cdots & 0\\
    \vdots & \vdots & & \vdots\\
    0 & 0 & \cdots & a_{nn}
   \end{vmatrix}=a_{11}a_{22}\cdots a_{nn}
    $$
   * 副对角线行列式：$$
   \begin{vmatrix}
    0 & 0 & \cdots & a_{1n}\\
    \vdots & \vdots & & \vdots\\
    0 & a_{(n-1)2} & \cdots & 0\\
    a_{n1} & 0 & \cdots & 0
   \end{vmatrix}=(-1)^{\tau(n(n-1)\cdots 1)}a_{11}a_{22}\cdots a_{nn}=(-1)^{\frac{n(n-1)}{2}}a_{11}a_{22}\cdots a_{nn}
    $$
   * 上三角行列式：$$
   \begin{vmatrix}
    a_{11} & a_{12} & \cdots & a_{1n}\\
    0 & a_{22} & \cdots & a_{2n}\\
    \vdots & \vdots & & \vdots\\
    0 & 0 & \cdots & a_{nn}
   \end{vmatrix}=a_{11}a_{22}\cdots a_{nn}
    $$
   * 下三角行列式：$$
   \begin{vmatrix}
    a_{11} & 0 & \cdots & 0\\
    a_{21} & a_{22} & \cdots & 0\\
    \vdots & \vdots & & \vdots\\
    a_{n1} & a_{n2} & \cdots & a_{nn}
   \end{vmatrix}=a_{11}a_{22}\cdots a_{nn}
    $$
   * 范德蒙德行列式：$$
   \begin{vmatrix}
    1 & 1 & \cdots & 1\\
    a_{1} & a_{2} & \cdots & a_n\\
    a_{1}^2 & a_{2}^2 & \cdots & a_n^2\\
    \vdots & \vdots & & \vdots\\
    a_{1}^{n-1} & a_{2}^{n-1} & \cdots & a_{n}^{n-1}
   \end{vmatrix}=\prod_{1\leqslant j<i\leqslant n}(a_i - a_j)(n\geqslant 2)
    $$
### 性质与推论
把原行列式$D$的行与列互换得到的新行列式称为转置行列式，记为$D^T$.
引入概念：$r_i$表示第$i$行，$c_i$表示第$i$列.

* 行列式和它的转置行列式相等，即$D=D^T$.
* 互换行列式中任意两行(列)，行列式变号.&emsp;&emsp;记作：$r_i\leftrightarrow r_j$ ($c_i\leftrightarrow c_j$)
    * 若有两行(列)的对应元素相同 $\Rightarrow$ 行列式等于$0$.
* 某一行(列)所有元素同乘$k\Leftrightarrow$ 用$k$乘行列式.
    * 某一行(列)中所有元素的公因子可以提前.&emsp;&emsp;第$i$行提出$k$，记作：$r_i\div k$($c_i\div k$)
    * 某一行(列)全为$0\ \Rightarrow$ 行列式等于$0$.
    * 若有两行(列)的对应元素成比例 $\Rightarrow$ 行列式等于$0$.
* 某一行(列)元素都是两数和，可拆成除这一行(列)以外，余下不变的两行列式的和.
* 把某一行(列)同乘$k$加到另一行(列)对应元素，行列式不变.&emsp;&emsp;记作：$r_i + kr_j$ ($c_i + kc_j$)
## 行列式按行(列)展开
> 在$n$阶行列式$D$中，划去元素$a_{ij}$所在的第$i$行和第$j$列，余下的元素按原来的顺序构成一个$n-1$阶行列式，记作$M_{ij}$，称为元素 $a_{ij}$的**余子式**. 记$A_{ij}=(-1)^{i+j}M_{ij}$称$A{ij}$为元素$a_{ij}$的**代数余子式**.

$n$阶行列式$D$等于它的任意一行(列)的各元素与其对应的代数余子式的乘积之和，即$D=a_{i1}A_{i1}+a_{i2}A_{i2}+\cdots+a_{in}A_{in}(i=1,2,\cdots,n)$

行列式某一行(列)的元素与另一行(列)的对应元素的代数余子式乘积之和等于零，即$a_{i1}A_{j1}+a_{i2}A_{j2}+\cdots +a_{in}A_{jn}=0(i\ne j)$
## 行列式的计算
* 爪型：$D_n=\begin{vmatrix}
    a_0 & c & c & \cdots & c\\
    c & a_1 & 0 &\cdots & 0\\
    c & 0 & a_2 & \cdots & 0\\
    \vdots & \vdots & & &  \vdots\\
    c & 0 & 0 &\cdots & a_{n-1}
   \end{vmatrix}$
    第一列加其它各列一定倍数，化为三角形行列式.
    解：作$c_1+(-\frac{c}{a_1})c_2+(-\frac{c}{a_2})c_3+\cdots +(-\frac{c}{a_{n-1}})c_n$
    $$
    D_n=\begin{vmatrix}
        a_0-\sum\limits_{i=1}^{n-1}\frac{c^2}{a_i} & c & c & \cdots & c\\
        0 & a_1 & 0 & \cdots & 0\\
        0 & 0 & a_2 & \cdots & 0\\
        \vdots & \vdots & \vdots &  & \vdots\\
        0 & 0 & 0 & \cdots & a_{n-1}\\
    \end{vmatrix}=(a_0-\sum\limits_{i=1}^{n-1}\frac{c^2}{a_i})a_1a_2\cdots a_{n-1}
    $$
* 在$n$阶行列式$D=\text{det}(a_{ij})$中，若$a_{ij}=a_{ji}$则称$D$为**对称行列式**，若$a_{ij}=-a_{ji}$则称$D$为**反对称行列式**
    有奇数阶反对称数行列式的值为$0$
## 拉普拉斯定理(仅作了解)

定义：

1. 在一个 $n$ 阶行列式 $D$ 中任意选定 $k$ 行 $k$ 列($1\leqslant k\leqslant n$)，位于这些行和列的交叉点上的 $k^2$ 个元素按照原来次序组成一个 $k$ 阶行列式 $M$，称为行列式 $D$ 的一个 **$k$ 阶子式**；在 $D$ 中划去这 $k$ 行 $k$ 列后余下的元素按照原来的次序组成的 $n-k$ 阶行列式 $M^*$，称为 $k$ 级子式 $M$ 的**余子式**
2. 设$D$的$k$级子式 $M$ 在 $D$ 中所在的行、列指标分别是$i_1,i_2,\cdots ,i_k$和$j_1,j_2,\cdots ,j_k$，则 $M$ 的**代数余子式**记为 $A=(-1)^{i_1+i_2+\cdots +i_k+j_1+j_2+\cdots +j_k}M^*$

定理：设在行列式 $D$ 中任意取 $k$ ($1\leqslant k\leqslant n$)行，由这 $k$ 行元素所组成的一切 $k$ 阶子式与它们的代数余子式的乘积之和等于行列式 $D$．即$D=A_1M_1+A_2M_2+\cdots +A_tM_t(t=\mathrm{C}^k_n)$
## 克拉默法则
若方程组 $\begin{cases}
a_{11}x_1 + a_{12}x_2 + \cdots + a_{1n}x_n = b_1 \\
a_{21}x_1 + a_{22}x_2 + \cdots + a_{2n}x_n= b_2 \\
\cdots\\
a_{n1}x_1 + a_{n2}x_2 + \cdots + a_{nn}x_n= b_3n
\end{cases}$的系数行列式$D\ne 0$，则方程组有唯一解
$$x_1=\frac{D_1}{D}，x_2=\frac{D_2}{D}，\cdots , x_n=\frac{D_n}{D}$$其中$D_j(j=1,2,\cdots ,n)$是将系数行列式$D$中的第$j$列元素换成方程组的常数项$b_1,b_2,\cdots ,b_n$所构成的行列式.

当$b_1, b_2, \cdots ,b_n$全为零时，则称其为**齐次线性方程组**
齐次线性方程组有非零解 $\Leftrightarrow$ 系数行列式等于零.