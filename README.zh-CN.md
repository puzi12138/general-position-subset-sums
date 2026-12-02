[English](README.md) · **简体中文** · [公开数学研究目录](https://github.com/puzi12138/math-research/blob/main/README.zh-CN.md)

# 三维一般位置向量的子集和

给定 $`n`$ 个实三维向量，任意三个不同向量都线性无关，它们的子集至少产生多少个不同的和？对每个 $`n\ge3`$，这个最小数为 $`\Theta(n^5)`$。空集的和也计入，相同的和只计一次。证明给出 $`n^5`$ 量级的绝对下界，并用模素数抛物线给出同阶构造，由此证明了 Carpenter、Defant 和 Kravitz 的猜想 5.1。[阅读证明](proofs/general-position-subset-sums/proof.zh-CN.md) · [猜想原文第 5.3 节](https://arxiv.org/html/2605.05498v2#S5.SS3)

## 恰选固定个数的向量

记 $`M(n,j)`$ 为恰选 $`j`$ 个不同向量时，不同和的个数所能达到的最小值。改用实平面上无三点共线的 $`n`$ 个点，最小值也相同。取补集可将 $`j`$ 层与 $`n-j`$ 层一一对应，因此令 $`h=\min(j,n-j)`$。

| 选取规模 | 结论 |
| --- | --- |
| $`\sqrt n\le h\le n/2`$ | $`M(n,j)=\Theta(h^2n^2)`$。[证明与平面归约](proofs/general-position-subset-sums/sparse-layer.zh-CN.md) |
| $`n^{1/6}\le h\le\sqrt n`$ | $`M(n,j)=\Theta(h^3n^{3/2})`$。[证明与同阶构造](proofs/general-position-subset-sums/sixth-root-layer.zh-CN.md) |
| $`h=\lfloor n^{1/10}\rfloor`$ | $`n^{26/15}\ll M(n,j)\ll n^{9/5}`$。下界能否达到，等价于一个四维格盒问题。[上下界与等价条件](proofs/general-position-subset-sums/tenth-root-layer.zh-CN.md) |
| $`2\le h=n^{o(1)}`$ | $`M(n,j)=n^{1+o(1)}`$。[极薄层的上下界](proofs/general-position-subset-sums/very-thin.zh-CN.md) |

## 四维整数格盒中的帽集

若每条实直线至多含有集合中的两个点，就称这个集合为帽集。记 $`F_4(L)`$ 为格盒 $`\{0,\ldots,L-1\}^4`$ 中帽集点数的最大值。八个对角方向的构造说明，对所有充分大的整数边长，下界至少为 $`(15\cdot2^{5/3}/16-o(1))L^{8/3}`$。沿坐标轴计数得上界 $`2L^3`$，确切的增长指数仍待确定。[构造及归一化容量的极限](proofs/general-position-subset-sums/affine-caps.zh-CN.md)

- [格盒分色、提升构造及其与固定大小子集和的关系](proofs/general-position-subset-sums/grid-capacity.zh-CN.md)
- [构造中两种同余格的显式基](proofs/general-position-subset-sums/cap-lattice-bases.zh-CN.md)
- [使两个格点重合的平面投影](proofs/general-position-subset-sums/cap-projections.zh-CN.md)
- [凸体边界及其邻域内的帽集](proofs/general-position-subset-sums/convex-boundary.zh-CN.md)
- [有限射影帽集的径向锥](proofs/general-position-subset-sums/projective-cones.zh-CN.md)
- [分离型三次图的实帽集密度](proofs/general-position-subset-sums/cubic-density.zh-CN.md)
