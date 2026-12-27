Status: pass

# 从凸几何、动力学和四维几何中抽出的证明动作

以下按问题族计数。087 的对称问题、一般问题、等号论文与形式化合计一族。取 087、362、342 归纳，从 088、086 检查动作能否移用。这里的“强”指能在指定版本定位相应论证或修改，“中”指有节选过程或能迁移一部分，“假设”指尚待独立验证。各卡成功率未知。

## 案例笔记

| 族及所读版本 | 成稿里改变进展的一步 | 公开过程能支持的判断 |
|---|---|---|
| 087，2026-09-22，对称 Mahler 体积积与等号 | 极性互换笛卡尔积与凸包和，精确体积因子先给出整族等号例。下界另需可行基概率与极体内单纯形体积的恒等式。要证等号体只有这一族，还需从积分缺额推出三球相交性质。 | 摘要 I 报告过截面归纳、旗和张量积等尝试无法取到尖锐常数，之后转向复化条带。摘要 II 是带有“下界已知”前提的独立尝试，不能把 I、II、III 拼成一次会话的先后顺序。[成稿 §1.2、引理 2.1–2.2、§§3–8](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-symmetric-Mahler-conjecture-and-its-equality-cases-September-22-2026/paper.pdf) · [摘要 I–III](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/reasoning_traces/symmetric-and-general-mahler-conjectures.pdf) |
| 362，2026-09-23，三维相对论 Vlasov–Maxwell 整体延拓 | 动量是受力的时间积分。取绝对值过早，在一个近光锥角区多出接收粒子能量的平方根。成稿在那里合并核，沿源粒子标签分部积分，再用占据时间压低接收端加速度的系数。 | 摘要 §§1–5 记载检验过绝对力估计、角度变化计数和移动截断，发现原时间窗太长，缩短时间窗以维持同一能量尺度。摘要还指出旧延拓判据的整体 Sobolev 正则性强于题设。成稿 §10 补了兼容的远场改造。[成稿 §§1.2、2、6–10](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Global-classical-solutions-of-the-three-dimensional-relativistic-Vlasov-Maxwell-system-September-23-2026/paper.pdf) · [过程摘要](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/reasoning_traces/relativistic-vlasov-maxwell.pdf) |
| 342，2026-09-23 原版与 10-06 修订，驯服形式与相容形式 | 存在相容形式可以转为排除正流障碍。若再指定上同调类，分离时允许变化的方向缩小。旧版推论 1.2 在一般情形写下锥等式。修订版用交叉配对的严格正性刻画可相容类，并给出严格包含的实例。 | 两版文字与 10-07 变更记录支持“修正了哪一条推论”。没有本族公开推理摘要，作者何时想到正流、是否先试过变形法均未知。[原版推论 1.2](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Taming-implies-compatibility-on-four-manifolds-September-23-2026/paper.pdf) · [修订版定理 1.2、例 8.6](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Taming-implies-compatibility-on-four-manifolds-October-6-2026/paper.pdf) · [版本说明](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Taming-implies-compatibility-on-four-manifolds-October-6-2026/README.md) · [修订日志](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/history.md) |
| 088，2026-09-24，Brannen 投影体体积极值 | 将两个单纯形相乘。积的棱面（余维一的面）各来自一个因子，因此归一化投影体体积严格乘法化，维数 20 的一个有理数比较即可推翻普适上界。论文注明前人已有不同构造。 | 可核对成稿的构造，首次选择乘积的历史顺序未知。[成稿定理 1、命题 3、5](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/A-product-counterexample-to-the-simplex-maximum-for-projection-body-volume-September-24-2026/paper.pdf) |
| 086，2026-10-05，三线性 Hilbert 变换 | 单尺度绝对估计跨 $N$ 个深度给出线性损失。成稿用四个锚点处积分为零的局部核。证明有限深度常数满足可吸收的不等式，从而消除深度依赖。 | 能读到哪些消去条件进了证明。为何最先选择它们、淘汰过哪些路线未知。[成稿 §2，命题 2.3、引理 2.4，§§9–10](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/An-L3-bound-for-the-trilinear-Hilbert-transform-October-5-2026/paper.pdf) |

**形式化边界。** 087 的 Comparator 分别覆盖对称下界、等号分类及一般体的几何界。这里用到的辅助透镜本身、函数不等式和历史选路不能仅凭这些末端陈述获得验证。088 有维数 20 的反例，所列形式化没有覆盖所有充分大维数的指数结论。362 的陈述包含原数据类上的整体经典解、有限时间光滑性与唯一性。342 的 `taming_implies_compatibility` 只量化某个相容形式，没有指定其上同调类，目录还指向旧稿。它并不认证旧稿的锥等式。086 所读目录条目未列 Lean。这里核对了仓库的范围说明与指定陈述，未本地重编译。[087 范围](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/docs/087.md) · [088 范围](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/docs/088.md) · [362 范围](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/docs/362.md) · [342 范围](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/docs/342.md) · [342 实际陈述](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/ComparatorChallenges/TamingCompatibility.lean)

## 把案例转成首次检验

下列首检和路线比较均为给新题的建议。它们允许否决路线。

<a id="s1"></a>
### S1　用乘积检验随维数变化的极值常数

- **触发与竞争路线。** 目标是“所有维数、所有对象”的尖锐界，已知每维候选等号体和数值 $c_d$。若可行类允许两个低维对象组成一个高维对象，先算积比直接变分便宜。若只知孤立的单个维数，先看它是否能拆成允许的维数组合。
- **首检。** 写出组合后的约束、对偶和测度因子。若 $F_{r+s}(A\times B)=g_{r,s}F_r(A)F_s(B)$，将两个候选体代入，与 $c_{r+s}$ 作精确比较。对上界，左边更大即有反例。相等则追踪等号传播，仍需证明一般对象的界与等号逆向。始终落在界内且无结构可提取，就转向变分或分解任意对象。查不到 $g_{r,s}$ 时先在最小非退化组合手算，保留交叉项。
- **发现与独立检验。** 087 引理 2.1 给 $P(A\oplus B)=P(A)P(B)/\binom{r+s}{r}$，适用于两种 Hanner 和。从区间 $P=4$ 恰得 $4^d/d!$。转到 088，不再使用极体，改用棱面面积法向量重算，从而 $R(A\times B)=R(A)R(B)$，其中 $R_d=|\Pi K|/|K|^{d-1}$。两个十维单纯形产生的比值为 $22\,355\,476/22\,020\,096>1$。一个问题确认等号候选，另一问题排除候选上界，二者都需要独立推出乘积公式。
- **近似反例。** 若题目限定严格凸且光滑，两个正维凸体的直积通常有边界线段。只有能给出保持题设的光滑逼近与泛函连续性时，才可迁移严格越界。即使能逼近，也不能据此转移“等号恰好达到”。成稿动作证据强，两族各有一次应用，普适性未知。[087 §2](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-symmetric-Mahler-conjecture-and-its-equality-cases-September-22-2026/paper.pdf) · [088 §§2–4](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/A-product-counterexample-to-the-simplex-maximum-for-projection-body-volume-September-24-2026/paper.pdf)

<a id="s2"></a>
### S2　在产生尺度损失的区域，先积分再取绝对值

- **触发与竞争路线。** 已有带符号的增量恒等式，逐项取模后丢了一个可指出的频率、角度或能量因子。列出直接估计在哪些尺度已经够用。若亏损局限于某一区，且项来自同一演化方程，优先在该区寻找精确导数。若所求本来就是总变差，或者符号可逐项任意选择，应优先估计占据时间或直接改善绝对界。
- **首检。** 冻结一个源标签和一组最坏尺度。将两个主项合写成导数加余项，显式对截断也求导。分别记下端点、截断导数和反馈项的系数。与原来损失的幂相乘，再对尺度求和。只有常数独立于待闭合的上界，且足以抵消损失，才扩大到全区。系数仍大或求和多出致命对数时，缩小角区、缩短稳定窗，或回到占据估计。
- **成稿与过程。** 362 中损失为 $\sqrt w$。成稿只在超过可求和阈值的区块用带符号恒等式，目标是使接收端系数之和达到 $O(w^{-1/2})$。检查翻倍所需时间是第二道门槛。只要尺度 $P=2^n$ 每次翻倍需要 $\gtrsim 1/\log P$，这些时间就不可求和。若第一道估计仅给可求和的翻倍时间，延拓论证中断。具体失败与缩窗见摘要 §§1–3、5。[成稿 §§2、6–9](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Global-classical-solutions-of-the-three-dimensional-relativistic-Vlasov-Maxwell-system-September-23-2026/paper.pdf) · [摘要](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/reasoning_traces/relativistic-vlasov-maxwell.pdf)
- **独立压力测试。** 086 的首检可直接写成 $\int w_I(u-jt,t)\,dt=0$（四个锚点各一个条件）。对核取模一般会破坏它。原局部形式保留符号后仍须做多尺度分解和吸收。这个例子支持“在取模前测试可用消去”。它没有接收粒子或源轨迹，不能支持同一分部积分公式。把模型核 $dt/t$ 在 $0<|t|<1$ 换成 $dt/|t|$，常数输入即可查出零均值失效。过程证据在 362 较强，跨族只支持选择取模时机。狭角轨迹机制属待检验的单例。[086 §2](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/An-L3-bound-for-the-trilinear-Hilbert-transform-October-5-2026/paper.pdf)

<a id="s3"></a>
### S3　用分离泛函查明哪些约束还能同时满足

- **触发与竞争路线。** 已知对象满足正性，想增加一个线性条件或固定一个类。总在微调代表时破坏正性。先写可动方向 $L$、仿射空间 $a+L$ 和开正锥 $C$。若点或仿射空间与锥可以分离，障碍是一个在 $L$ 上为零、在正方向取正值的泛函。相较于直接解非线性方程，只要已有正对象能与该泛函配对，排除障碍有直接着力点。
- **首检与换路。** 自问“若有目标代表，它与哪个已知测试对象必须严格正配对？”先算一个明确配对。算得零或负即检查是否真的满足全部测试条件。若满足，固定类路线应停止。若所有可枚举方向都正，仍欠**全部**分离泛函的排除。核对正锥的拓扑、截取的子空间、极限方向。没有合适的分离或闭性，改回显式构造或调整允许变化的参数。
- **发现与反证。** 342 修订稿的固定类检验针对 $C=K_J^t\cap (H_J^-)^\perp$ 及其闭包。例 8.6 的四维环面上，作者构造的 $J$ 同时被 $a_+=[U+V]$、$a_-=[U-V]$ 中的形式驯服。这里 $U=dx_1\wedge dx_2+dx_3\wedge dx_4$，$V=dx_1\wedge dx_3-dx_2\wedge dx_4$。直接算出 $U^2=V^2$，故 $a_+\cdot a_-=0$。任一若相容便须与另一个严格正配对。另有相容类存在，因此从“某个解”升级到“给定类中有解”会失败。修订稿在 $h_J^-=b_2^+-1$ 的情形恢复锥和等式。对一般存在性，分离仅是第一步。还须做椭圆修正、证明正密度部分闭合，并使修正项消失。[原版推论 1.2](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Taming-implies-compatibility-on-four-manifolds-September-23-2026/paper.pdf) · [修订版 §§2–8](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Taming-implies-compatibility-on-four-manifolds-October-6-2026/paper.pdf)
- **独立检验。** 087 命题 8.1 用三点的已知距离，把“存在中位点”改成 $x+y$ 是否落入一个紧凸集 $D$。其中 $D$ 汇集两个允许的方向向量和剩余范数预算。等号体的端点渐近给出每个 $v$ 的支持函数界 $\langle x+y,v\rangle\le h_D(v)$，凸分离完成存在性。这里紧凸性保证能从所有方向返回同一个见证。若 $D$ 非凸，只能由支持函数恢复闭凸包，例如 $D=\{-1,1\}$ 的所有方向检验都接受 0。两族的成稿动作证据强，342 错误的版本边界清楚。其探索顺序未知。[087 §8，命题 8.1](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-symmetric-Mahler-conjecture-and-its-equality-cases-September-22-2026/paper.pdf)

<a id="s4"></a>
### S4　反推辅助域的边界分布以保住尖锐常数（单例）

- **机会。** 实多面体是条带交 $A=\{x: |b_i x|\le1\}$，极体由带正负号的行向量生成。候选证法把极体内单纯形的体积化为选基概率，但投影分布若有权重就丢尖锐常数。与继续优化截面归纳相比，一个更便宜的问题是“一维采样坐标怎样恰好服从体积分所需的均匀律？”
- **首检。** 在一维写出均匀角 $\theta$ 的目标高度。圆的高度 $\sin\theta$ 给反正弦分布，直接用圆有权重损失。在右半圆取高度 $2\theta/\pi$，反射补全三角波，可得均匀高度和独立的分支符号。接着检查该边界数据能否由单叶全纯映射实现、半宽是否凹，以及其余行能否落入同一域。只配好边缘分布而无可行基总质量下界，停在候选恒等式，转查实几何铺砌。
- **证据与边界。** 087 对称稿 §§3–6 实现了这些要求。独立均匀角经透镜映射提供可行基概率，孤立零点的质量下界使概率之和至少为 1。内部互不相交的可行单纯形包含在极体中，给出体积积下界。公开摘要 I 记载了另一坐标旋转下的构造及若干未得尖锐常数的路线。一般体稿没有成对条带假设，改用锥和高斯投影。它是同族近似反例，只能检验边界。088 也有仿射不变体积极值，但投影体由棱面线段的和产生，其积公式不要求边界分布。尚未找到独立问题族用同一透镜完成相同概率—体积转换。此卡仅为待检验的迁移假设。[对称稿引理 3.1、§§4–6](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-symmetric-Mahler-conjecture-and-its-equality-cases-September-22-2026/paper.pdf) · [过程摘要 I](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/reasoning_traces/symmetric-and-general-mahler-conjectures.pdf) · [一般体稿 §§2–4](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-Mahler-Conjecture-for-General-Convex-Bodies-September-22-2026/paper.pdf) · [088 引理 2](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/A-product-counterexample-to-the-simplex-maximum-for-projection-body-volume-September-24-2026/paper.pdf)
