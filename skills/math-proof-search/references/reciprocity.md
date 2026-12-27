# 同一道不变性问题的另一条路线

<a id="k1"></a>
## K1　让端点互易迫使中间不等式取等（待检验的迁移假设）

**成稿中的决策。** 族 168 的问题是两个仅有偏序同构的 Bruhat 区间是否有相同的等参数 Kazhdan–Lusztig 多项式。已知带标号的图层可以比较；困难是题面没有给根标号之间的同构。2026-09-24 稿保留两侧各自的实现，从第二侧运来边的顺序，不要求它在第一侧也来自反射序。局部化后，两个端点在公共边模中的像原本需要证明相等，但此时只得到带已知次数移位的包含 $I_e\subseteq f_eJ_e$。这仍足以给出每步 Hilbert 级数的单边界。[成稿导言「The proof mechanism」](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Combinatorial-Invariance-of-Kazhdan-Lusztig-Polynomials-September-24-2026/build/01-introduction.tex)

**被改变的目标。** 取 $0<q<1$ 后，各步界可按非负矩阵传递。先合成全程，利用两边的路径计数与互易关系钉住端点。每个传递矩阵的对角元为一，因此任一分量上严格的亏损都会保存到终点。端点取等迫使沿途每条局部包含都取等，再倒序加回边条件，取得下层归纳所需的自由性。成稿确实给出了顶层不变性。Lean 范围声明覆盖任意 Coxeter 系统之间相应的等参数不变性。本次未重放；没有本族公开推理摘要，何时选择这一路线未知。[成稿的末步比较及同时归纳](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Combinatorial-Invariance-of-Kazhdan-Lusztig-Polynomials-September-24-2026/build/05-comparison.tex) · [Lean 范围与声明入口](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/docs/168.md)

**给新题的首检。** 当局部想证明等式却只会一个方向，先别丢掉这半条结论。与逐点构造逆映射相比，只有在全程两端另有独立恒等式、且中间误差在传递中同号并可见时，才优先“端点逼等”。写下两步 $u_{i+1}=M_i u_i-d_i$，把一个坐标的 $d_i>0$ 注入第一步，把它传至实际观测的终点；若结果必为正，就去找两端相等的理由。若终点只观察总量，须证明该总量给每一可能亏损严格正权重。若传递可消去该坐标或误差能变号，应改证局部逆包含，或改选能看见它的端点量。例如非负投影 $\mathrm{diag}(1,0)$ 会抹去第二坐标的亏损，端点相同仍不足以返回局部等号。这个小算例只检验逻辑门槛。本卡只有一个已读研究问题族，迁移强度待检。

**同题跨团队的边界。** 2021 年团队借模型发现超立方体分解，以指定分解给递归公式，换任意分解是另一条明写的猜想。此处的端点比较没有证明那个任意分解公式。两份成稿揭示不同动作，按一个数学问题计，不能互作独立复现。可用第一步区分：若能构造两个题内分解，就检验选择依赖；若只能把一侧边序运至另一侧，就实算两步传递并找独立端点式。[外部论文的定理 3.7 与猜想 3.8](https://arxiv.org/pdf/2111.15161v1#page=12) · [对这条先行路线的讨论](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Combinatorial-Invariance-of-Kazhdan-Lusztig-Polynomials-September-24-2026/build/01-introduction.tex)
