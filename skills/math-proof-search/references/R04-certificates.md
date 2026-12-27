Status: pass

# 两个有限证书承担了哪些量词
状态：已对读成稿、核查材料和形式声明的范围。版本统一固定于 2026-11-24 仓库快照。两族均无目录所列的公开推理摘要，设计的先后次序未知。

<a id="c1"></a>
## C1　六维互无偏基 · 族 266

**成稿中的决策。** 固定第一组为坐标基后，第二组仍是任意六阶复 Hadamard 矩阵。即便排除了标准 Fourier 对，也没有处理其他第二组；直接搜四组又须同时解大量等式。手稿改为让第二组在有严格误差界的闭相位球内移动，再给所有可能的额外向量建立覆盖。若四组真存在，则同一相位球的两张相容图中必须出现两个互不相交的正交六团，且两团之间 36 条无偏边全在。删边只用必要条件。图上出现该模式仅意味着这个球尚待处理。检验须允许两向量共享同一个第二组的位移。[成稿的变换和既有路线](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026/build/sections/introduction.tex) · [相容图的蕴涵方向](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026/build/sections/exclusion.tex)

**实际的失败及恢复。** 10 月 4 日执行记录里，首轮 C 的 22,379 条输入有 163 条撞到图搜索上限。它们全部经 B 再细分成 1,127 条记录，末轮 C 才全部消去。这里有运行时序证据。文中说明 9 月 7 日运行的完整证据未找回。10 月 26 日仓库恢复了核查材料；现存 Python 检查器核对分片覆盖、失败记录与后继记录的对应，数值 C++、浮点舍入和编译器条件另有责任。本文未重跑此数值计算。[执行表与回退](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026/build/sections/execution.tex) · [保存记录的检查范围](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026/verification/saved-run/VERIFY.md) · [发布历史](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/history.md)

**哪一部分形式化。** 上界三依赖数值排除及算术契约；`MUBSix` 的上界是五，另有 Fourier 消失定理；`HadamardCubeFiber` 处理其中一个消去引理。一个族计一次。计算路线证据强，作者最初优先它的心理动机未知。[Lean 范围及两个声明](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/docs/266.md)

**给新题的首检。** 全称排除中若参数可归一化、有紧的剩余域，且整体可行会迫使少数局部对象两两相容，可以先试“闭覆盖上的必要相容条件”。和消元法竞争时，挑边界相交的两个参数块，从一个假定真解出发逐步指出它必落到哪个块、留下哪几条边；给每次删边写舍入裕量。同时试消去一个变量，看能否直接降维。删掉一条边只淘汰使用它的配置。若细分后能证明一个小块内的每一种目标模式都缺边，且覆盖证明封闭，预算优先给细分；若边界漏解、同一精确对象的标签会碰撞且无法证明其分离，撤回排除结论。全覆盖成立但图过密，只能保留“未决”或改良相容条件。近似对照是成稿引言列举的某个 Fourier 子族的严格排除：局部证书可保留，全空间的覆盖义务仍在。此操作只证明上界，达到该界还须给出下界构造。[覆盖与存在下界](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/The-maximum-number-of-mutually-unbiased-bases-in-dimension-six-September-24-2026/build/sections/introduction.tex)

<a id="c2"></a>
## C2　Snaky 棋局 · 族 187

**成稿中的决策。** 无限棋盘上枚举对手的下一步没有有限分支界。成稿用三元组记录一个充分条件：己方已占集合 A、未被对手占据的有限区域 T、余下己方步数 h。要把若干子局面倒推成父局面，落下枢轴后须已占所有子局的必需格；各子区域的公共交集也须都已被己方占有。对手一步只能占一个空格，所以至少有一个子局未受破坏。即使枢轴本来属于己方，策略也要安排合法的实际落子并计步。最终证书把必需格降到了空集。论文也给出 25、35 步路线；它们用不同的开局或保留额外局面信息，同属一个问题。[开局、比较及证明概览](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Snaky-in-21-Maker-moves-September-25-2026/build/introduction.tex) · [组合规则](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Snaky-in-21-Maker-moves-September-25-2026/build/templates.tex) · [证书的前两项及末项](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Snaky-in-21-Maker-moves-September-25-2026/build/certificate-proof.tex)

**可复核的一步。** 先取同一列五颗己子，枢轴落在 (1,4)，两处下一手获胜点为 (1,3)、(1,5)，须先验证这两个格在未被对手侵入的区域内。这是倒推规则的一个实例。我们用该版原始 Python 核查器与原表在本地重算，得到 728 项、末项必需格 0、支撑 251 格、高 21，核查表的 SHA-256 为 `3fa12d36a6d4dbb185e3f2808c8dfde13d85ee309afbca030d6ad17ae9fe3d04`。从表到获胜策略的含义依赖组合规则。此版顶层 Lean 声明涵盖无限棋盘上每一种合法应手与 21 次实际己方落子，有限 17×17 限制见手稿；较早证书的重建另有声明。本次只运行了 Python 核查器。[核查器与数据](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/preprints/Snaky-in-21-Maker-moves-September-25-2026/verification/verify_certificate.py) · [形式化范围](https://github.com/openai/math/blob/3344da59991ed94f9ba711217b29c1d760badfa6/lean/docs/187.md)

**给新题的首检。** 当目标是“存在一个策略，对一切应手获胜”，已有多个残局只差资源不被占据，先找一手把两种残局的前提同时备好。与正向博弈树相比，倒推值得优先的信号是对手每次破坏的目标数有上界，且胜利在多一颗己子后仍成立。写出两个子局的 A、T 和交集，实际找一手合法应对，尝试同时击穿两支（含区域外落子）；另查枢轴已归己方时如何花掉本回合。若找不到并能用集合恒等式排除，再组合第三支。若交集中仍有对方可用格，须把除枢轴外的这些格加入父局的**必需己子集**，并重新验证能从开局达到该前提。令枢轴为 p，合成式为 A=((∪Aᵢ)∪(∩Tᵢ))∖{p}、T={p}∪(∪Tᵢ)、h=1+max hᵢ。无法达到新前提就改走正向分支。把对手每手改为可占两个格，前述双威胁立即失效。强博弈里还须处理对方先完成图形的终局。此具体组合律只有一族实证，是待检验的迁移假设。它与 C1 共用“每个真对象都有去处”的核查义务，给出结论的数学机制各自成立。
