Status: pass

# 撤稿中的决定性一步：带符号计数

<a id="w1"></a>
## W1　分裂阿贝尔八维簇上的 Weil 类

**旧稿用了什么。** 旧稿拓扑部分要把带符号双点数降为零，从而调用消去定理。其局部式 `top:trace-signs` 取源维数 8，给反向稳定化迹记 +1；从 I(f₁)=−m<0 开始，插入 m 次便宣称达到零。后面的手术需要这个等式精确成立。[撤回前的拓扑章节，adc7f12](https://github.com/openai/math/blob/adc7f1241b42e322a6451854ab7e4b4c146bf78a/preprints/Algebraicity-of-Weil-classes-on-split-abelian-eightfolds-September-18-2026/build/sections/03-topology.tex)

**什么证据改变了结论。** 撤稿说明指出尖点两分支的源定向相反。按原稿自己的符号约定，每个反向迹贡献 −1，因此新计数是 −2m，消去定理的零计数假设不成立。两个下游手稿分别依赖该构造的改写，一同撤回。修订后的判断是“该证明留下空缺”，原代数性命题的真假仍须别证。通知署 2026-10-06，仓库 10-07 更新记录了此事。谁首先尝试了什么修复、是否存在可用的相反局部手术均未知。[撤稿通知](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Algebraicity-of-Weil-classes-on-split-abelian-eightfolds-September-18-2026/README.md) · [Kuga–Satake 依赖](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Algebraicity-of-Kuga-Satake-Correspondences-for-K3-Surfaces-October-3-2026/README.md) · [K3 乘积依赖](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-rational-Hodge-conjecture-for-products-of-K3-surfaces-October-4-2026/README.md)

**给新题的首检。** 若主障碍是一个离散不变量，备选路线为“重复局部修改把它调到目标值”与“换全局构造绕开该不变量”。先只插入一个局部模型，用同一套定向和交点次序从定义重算改变量 Δ；在原稿数据设 m=1 就得到 −1→−2。再检查允许的改变量的非负整数组合能否达到需要的差，并检查修改后的对象仍满足定理其他假设。若方向错，增加同类修改次数只会扩大偏差；标记所有使用零计数的依赖边，转查另一种获准修改或全局构造。具体符号修复无正例；此条作为排除错误路线的边界证据，非成功修复实例。三份通知记为同一次缺陷传播。[同批修订和撤回记录](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/history.md)
