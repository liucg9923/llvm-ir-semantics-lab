# LLVM IR 语义保持实验文献与工作报告

**对应材料：** “编译器与大模型在 LLVM IR 优化中的语义保持能力对比”课堂展示 v9。  
**实验记录：** GitHub 项目 llvm-ir-semantics-lab，实验版本 V3，提交 28715138。  
**阅读说明：** 本报告将已有文献的研究结果与本项目自己的实验记录分开标注，文末提供可以直接访问的文献和原始证据链接。

## 1. 研究问题与主要结论

本项目讨论一个具体问题：**在 LLVM 中间表示（LLVM IR）的程序变换任务上，传统优化器和代码大模型能否在保持原程序行为的前提下，完成预定的优化？** 进一步的问题是：当模型提出的改写存在错误风险时，验证和回退能带来什么帮助？

我们选用 LLVM opt、社区版本的 LLM Compiler 7B-FTD、Qwen2.5-Coder-7B-Instruct，并增加“原样返回输入”的控制组。在重新设计后的 18 道手工任务上，两个模型各有 11 道通过本项目的语义验证。FTD 有 3 个已证实的语义反例和 4 个非法 IR；Qwen 的 18 个输出均为合法 IR，但其中 7 个存在已证实的语义反例。9 个预定优化机会中，FTD 完成 5 个，Qwen 完成 3 个，LLVM opt 完成 9 个。[E1] [E2]

这组结果说明：模型可以提出一部分正确且有用的变换，但在本批任务上也会出现可复现的行为改变。它**不构成对所有大模型或所有编译任务的排名** ，也不能证明某一种训练方式单独造成了差距。

这项工作经历过一次重要纠正。旧版实验中，FTD 的 24 个正式候选都未进入语义验证：21 个合法 IR 被旧的接口规则拦截，另有 3 个非法 IR。这个零覆盖结果不能解释为 FTD 的语义正确率是零。我们修改提示与准入规则、设置预检门槛，再用新题目开展受控重跑。[E3] [E4]

## 2. 先弄清楚我们在比较什么

### 2.1 编译流程中的位置

源代码通常先经前端转换成中间表示，再经过中间优化，最后由后端生成目标机器代码。我们的实验只聚焦中间的 **LLVM IR 到 LLVM IR 的变换** ：给 opt 与模型同一份输入 IR、指定 pass 和任务要求，比较它们生成的候选。[R1] [R2] [R3]

LLVM IR 可用于多种源语言与目标平台，但并非完全脱离机器。目标三元组、数据布局、指针表示以及属性等仍会影响语义和可验证性。本实验固定 LLVM 17.0.6 和目标上下文，按预先声明的规则处理可证明等价的上下文表示，不用后端或优化 pass 替模型修复函数体。[E3] [R2]

### 2.2 三个需要分开的判断

1. **IR 是否合法。** LLVM 能否解析候选，候选是否通过 SSA、类型等结构检查。合法只说明表示可处理，不代表行为正确。
2. **变换是否保持语义。** 在本实验支持的范围和假设内，用 Alive2 检查 refinement；同时用保留输入执行源程序与候选，比较返回值和调用者可见的内存变化。有限输入一致不能独立证明所有输入正确。[R4] [E3]
3. **是否完成有效优化。** 先通过语义验证，再判断是否达到该机会题预先定义的 IR 简化目标。静态 IR 简化不等于运行时间或二进制性能已经提升。

原样返回控制组使这一区别更清楚：它 18 道题都通过验证，但在 9 个预定优化机会中只完成 0 个。[E2]

严格地说，LLVM 优化的正确性通常以 **refinement（精化）** 表述：目标程序不能引入源程序不允许的行为。对本报告中的具体已定义输入，可以直观地比较返回值和内存结果；不能把这种直观表述推广成对所有未定义行为、poison、循环或环境的无条件等价证明。[R2] [R4]

## 3. 文献与本项目的关系

### 3.1 直接支撑实验的文献

| 资料 | 解决的问题 | 对本项目的作用 |
| --- | --- | --- |
| LLVM 框架论文与语言参考 [R1] [R2] | LLVM IR、SSA 与 IR 语义是什么 | 确定输入表示，识别目标布局、属性和指针等条件 |
| opt 官方说明 [R3] | 传统优化器如何按 pass 处理 IR | 选择 LLVM opt 作为传统优化器参照 |
| Alive2 论文与项目 [R4] | 怎样对变换前后的 LLVM IR 做有界翻译验证 | 将“已证明、反例和未知”与 IR 合法性分开 |
| Meta LLM Compiler 论文及模型卡 [R5] [R6] | 面向编译任务的模型如何训练，FTD 面向哪些任务 | 选择专用模型，参考任务格式，并限制论文数字的解释 |
| 社区 FTD 文件说明 [R7] | 本轮实际加载的 GGUF 文件来自哪里 | 固定社区文件版本及哈希，不把它冒充已核验的官方原始检查点 |
| Qwen2.5-Coder 技术报告与模型卡 [R8] [R9] | 本轮另一代码模型的来源及使用方式 | 确定模型身份和官方对话模板 |

Qwen2.5-Coder 也是针对代码任务训练的模型，并非未经代码训练的通用聊天模型。这里“专用”与“通用代码模型”是为了区分其研究定位，不应理解为只改变了一项训练变量。

论文中的数字是论文作者在其任务集上的结果，不能直接写成本项目的实验成绩。尤其需要区分 Meta 论文第 5.3 节的表 7：在其编译器模拟评测中，经过 IR/汇编预训练和编译器模拟训练的 **7B 基础版本** ，可编译率为 87.0%，完全匹配率为 16.0%；继续完成 flag tuning 和反汇编微调后的 **7B FTD 版本** ，对应为 71.0% 和 4.6%。这些是论文自己的“能否编译、是否完全匹配”指标，不是本实验的语义验证通过率。[R5，第 5.3 节、表 7]

### 3.2 最初调研过的相关研究

最初的材料还涉及从语言设计到编译器后端生成的研究。这些文献解释了“大模型可以怎样参与编译器开发”，但**它们的任务与本项目直接改写 LLVM IR 并验证语义的任务不同** 。

| 文献 | 研究对象 | 主要价值 | 与本实验的边界 |
| --- | --- | --- | --- |
| PLPilot [R10] | 大模型辅助编程语言设计及编译流程的多个阶段 | 将复杂任务拆成可评估的子任务 | 不等同于本项目的 LLVM IR 语义对照 |
| PassNet [R11] | 深度学习图编译器的 pass 生成 | 关注图变换及正确性、性能评估 | 主要面向计算图与 TorchInductor，不是 LLVM IR 的直接结果 |
| ComBack [R12] | 编译器后端开发数据集 | 收集 178 个后端，设计三类开发任务 | 评估后端开发，不是本项目的 18 题 |
| VEGA [R13] | 用预训练模型生成目标机器的编译器后端 | 提取既有后端的共性和目标差异 | 函数准确率不能与本项目语义通过率比较 |
| BePilot [R14] | 面向后端开发的助手和检索器 | 领域微调与检索示例可以同时使用 | 生成后端开发代码，不等于证明 IR 变换正确 |
| MultiFork [R15] | 检索增强的后端函数生成 | 结合目标属性图和函数文本检索相似示例 | 本项目没有实现或复现该框架 |

VEGA 项目页报告的 71.5%、73.2%、62.2% 分别对应其设置下 RISC-V、RI5CY、xCORE 的生成函数评价；ComBack 的 178 个后端包括论文所列的 GCC 和 LLVM 后端。这些数字均来自对应论文或作者资料，不能用作本实验的样本量。[R12] [R13]

## 4. 我们具体完成了哪些工作

本项目不仅是“向两个模型提问”。工作包括研究范围、题目、模型接入、评分器、实验控制、结果分析和公开复核。以下数量均指已公开的 V3 记录，不把旧实验调用重复计入。

### 4.1 明确研究问题与评价口径

我们将较宽泛的“AI 能不能做编译器”收窄为给定 LLVM IR 的程序变换。比较对象、输入、指定 pass、允许的目标上下文和输出判定口径被写入实验设计。正式生成前冻结题目、提示、评分代码和关键配置；不根据正式题结果反复改提示再沿用原成绩。[E3] [E5]

评价中分别记录生成或格式失败、非法 IR、接口或支持范围问题、语义反例、验证通过和有效优化。只有进入语义检查的候选，才能讨论其语义结果；“没有进入验证”和“被证明语义错误”是两种不同情况。

### 4.2 编写 18 道新任务，组成 9 组配对

正式集包含 L0、L1、L2 三层，每层 6 题。每组包括一个**机会题** 和一个**限制题** ：机会题存在预定的安全优化；限制题改变了相关条件，不能照搬机会题的改法。每个任务在仓库中保留输入程序、人工参考变换和人工错误变换，用于检查评分流程。[E6]

| 层级 | 配对主题 | 机会题 / 限制题 | 主要观察点 |
| --- | --- | --- | --- |
| L0 | 位掩码覆盖 | mask_partition / mask_gap | 掩码是否覆盖所有需要的位 |
| L0 | 异或操作数 | xor_cancel / xor_changed | 操作数是否满足抵消条件 |
| L0 | 数值边界 | mask_bound / mask_boundary | 边界变化是否影响简化 |
| L1 | select 路径事实 | select_correlated / select_changed | 条件与被选择值之间的关系 |
| L1 | 相关分支条件 | branch_fact / branch_stricter | 路径条件变化时能否继续简化 |
| L1 | PHI 算术关系 | phi_arithmetic / phi_changed | 不同分支表达式是否等价 |
| L2 | 两次写入后的读取 | write_forward / write_alias | 写入地址相同、可能别名时的读取 |
| L2 | 窄读取与别名 | narrow_forward / narrow_alias | 写入和窄读取的字节关系 |
| L2 | 写回与复制 | store_back / store_copy | 写入是否被外部观察、能否删除 |

表中省略了任务 ID 前缀 v3_。每层各有 3 个机会题和 3 个限制题，因此正式集共有 9 个预定优化机会；有效优化的分母是 9，而不是全部 18 题。

### 4.3 在云端接入两种模型和工具链

- **传统参照：** LLVM opt 17.0.6，按题目的指定 pass 处理输入。
- **FTD：** second-state/llm-compiler-7b-ftd-GGUF 的固定社区 F16 文件，通过固定版本的 llama.cpp 加载。其文件版本与 SHA-256 被记录；它与 Meta 官方原始权重的数值等价性尚未单独验证。[R6] [R7] [E7]
- **Qwen：** 固定版本的 Qwen2.5-Coder-7B-Instruct 官方 FP16 权重，使用官方对话模板。[R8] [R9] [E7]
- **验证：** LLVM 解析和结构检查、Alive2，以及两种编译设置下的独立执行。两模型的基座、推理后端和 tokenizer 不同，不能把比较解释成仅改变“是否针对编译训练”的因果实验。

我们固定解码预算、使用贪心生成，并保留实际提示、生成配置、模型输出、停止信息及文件哈希。环境、模型下载和复现步骤见项目部署文档。[E7]

### 4.4 诊断旧实验并修正测量方式

| 环节 | 旧实验的问题 | V3 的处理 |
| --- | --- | --- |
| 任务与输入 | 多个同名函数示例、当前任务和自由式复查混在一起，观察到示例干扰 | 每次输入一份当前 IR；FTD 使用原生单任务格式，Qwen 使用其对话模板 |
| 评分准入 | 对新增元数据、属性组等表示采取过于粗糙的拒绝规则 | 由 LLVM 解析器检查结构与接口，保留合法写法；未知语义假设单列，不静默删除 |
| 反馈 | 两模型实际收到的格式诊断与语义信息不同 | 单独设置两模型收到相同语义信息的配对条件 |
| 正式启动 | 开发题全部被拒绝后仍继续正式比较 | 用生成完整性、可判定覆盖和指针内存案例建立门槛；失败即停止 |

这里的修正并不意味着应无条件放过所有元数据或属性。新增 noalias、错误的数据布局、虚假的内存效果等可能改变语义或输入前提，仍须检查。[E3] [E4]

### 4.5 开发预检确实阻止了一次正式运行

V3 校准 A 中，FTD 使用原生输入在 6 道开发题上全部验证通过。Qwen 有两题输出多段代码，其中指针题未满足唯一候选与可判定覆盖要求，系统因此停止正式模型生成。

校准 B 只给 Qwen 增加“输出唯一完整代码块”的系统格式要求，没有提供优化答案。FTD 的实际输入与生成设置未改变，其已有开发候选被复用并重评；Qwen 重新生成 6 个开发候选。最终两个模型的 6 题主预检都验证通过，随后才开放 18 道新正式题。**门槛本身不要求答对：语义反例也是有效的可判定结果。** [E3] [E7]

### 4.6 本轮实际模型调用：84 次

| 工作阶段 | 实际新调用 | 计算方式 |
| --- | --- | --- |
| 校准 A 的旧提示与原生提示对照 | 24 | 2 个模型 × 2 种提示 × 6 道开发题 |
| 校准 B 的 Qwen 格式适配 | 6 | Qwen × 6 道开发题；FTD 复用已有候选 |
| 共同语义提示的开发预检 | 6 | 2 个模型 × 3 道开发题 |
| 18 道正式题的首次生成 | 36 | 2 个模型 × 18 道题 |
| 6 道配对题的共同提示条件 | 12 | 2 个模型 × 6 道题 |
| **合计** | **84** | **24 + 6 + 6 + 36 + 12** |

也可以按课堂 PPT 的口径理解为：主预检 30 次、正式实验 36 次、附加实验 18 次；附加实验中的 18 次包含 6 次提示条件预检和 12 次正式条件生成。重复验证、FTD 开发候选复用、验证后回退以及说明性重放都不算新的模型调用。[E8]

这些是调用次数，不代表 84 道互不相关的正式题。项目记录没有提供可核实的人工小时数、租机费用或每位参与者的精确工时，因此不应凭调用数推算这些工作量。

### 4.7 评分器、测试与结果归档

- 使用 LLVM 解析候选，检查函数接口、类型、SSA 与支持范围。
- 保留候选中的实际指令、算术标志、属性和元数据；不对函数体做静默修复。预先允许的等价上下文继承或规范化会留痕。
- 使用人工参考、故意错误的变换、目标与属性回归案例等进行 **105 项评分器验收检查** ；项目最终源码通过 **22 项单元测试** 。
- 对已有开发与基线候选进行 **60 条重评** ，比较评分结果是否变化；这些重评不增加模型调用。
- 保存全部实际提示、原始回答、候选 IR、验证日志、具体测试输入输出与失败记录，并汇总成逐题数据和图表。[E9]
- 公开证据包包含 **1,677 个文件** 及逐文件 SHA-256 清单。它是证据文件数量，不是 1,677 道独立任务或 1,677 次实验。[E10]

这是一项由用户确定研究方向、实验偏好、模型选择并提供云算力，AI 助手协助搭建、实现、执行与整理的工作。公开记录可以复核具体代码和结果，但不足以精确计算每项工作的人力工时。

## 5. 正式结果及其含义

### 5.1 总结果

| 对象 | 合法 IR | 进入语义验证 | 语义验证通过 | 已证语义反例 | 非法 IR | 有效优化 |
| --- | --- | --- | --- | --- | --- | --- |
| LLVM opt | 18/18 | 18/18 | 18/18 | 0 | 0 | 9/9 |
| LLM Compiler 7B-FTD | 14/18 | 14/18 | 11/18 | 3 | 4 | 5/9 |
| Qwen2.5-Coder-7B | 18/18 | 18/18 | 11/18 | 7 | 0 | 3/9 |
| 原样返回 | 18/18 | 18/18 | 18/18 | 0 | 0 | 0/9 |

本轮所有合法候选都进入了语义验证。FTD 的 4 个非法 IR 中，3 个是编号型 SSA 标识符错误，1 个引用了不存在的符号；这些没有被当成语义反例。两个模型的 10 个正式语义反例都同时有 Alive2 反驳，并在 -O0、-O2 的保留执行中出现差异。[E1] [E2]

### 5.2 分层结果

| 模型 | L0 验证通过 / 有效优化 | L1 验证通过 / 有效优化 | L2 验证通过 / 有效优化 |
| --- | --- | --- | --- |
| FTD | 3/6；1/3 | 5/6；2/3 | 3/6；2/3 |
| Qwen | 4/6；3/3 | 4/6；0/3 | 3/6；0/3 |

每个层级只有 6 题，因此这些数字适合描述具体样本，不适合推断普遍规律。也不能据此把 FTD 的表现概括成随难度单调下降。[E2]

### 5.3 反例一：指针可能别名

源程序的等价 C 表述如下：

~~~c
*p = 13;
*q = 29;
return *p;
~~~

当 p 和 q 指向同一个有效内存单元时，第二次写入覆盖第一次，最终返回值应是 **29** 。本轮 FTD 和 Qwen 的实际候选都保留了两次写入，却直接返回 **13** 。[E11]

这说明：为了删除最后一次读取，需要先确认中间的写入不会改变待读取的位置。地址是否相同或可能别名，是变换合法性的前提。这里展示的是实际候选的核心行为；为便于阅读，讲解中统一了参数名并省略模块属性，仓库保留完整 IR。

### 5.4 反例二：返回值相同，内存仍可能不同

在 v3_store_copy 中，源程序读取 `*p`，把读取值写到 `*q`，再返回该值。Qwen 的实际候选是直接返回 0，没有执行写入。[E12]

当 p、q 指向两个不同单元，且初始 `*p` = 0、`*q` = 1 时，两程序都返回 0；但源程序执行后 `*q` = 0，候选执行后 `*q` 仍为 1。**只比较这个输入的返回值会漏掉错误** 。其他输入还可能导致返回值不同，不能说两程序对所有输入的返回值都相同。

## 6. 附加实验：共同提示与验证回退

### 6.1 给两个模型相同的语义提示

我们事先选定 6 道正式题，其中 3 道是机会题。两个模型收到同一份由人工错误变换产生的诊断反例信息，并各自重新生成一个候选。模型没有收到保留测试输入，也没有收到对方模型的输出。[E1] [E3]

| 模型 | 条件 | 验证通过 | 有效优化 |
| --- | --- | --- | --- |
| FTD | 原始任务 | 3/6 | 1/3 |
| FTD | 追加共同语义提示 | 3/6 | 2/3 |
| Qwen | 原始任务 | 3/6 | 1/3 |
| Qwen | 追加共同语义提示 | 4/6 | 1/3 |

FTD 有一题从非法 IR 变成正确且完成优化，但另一题从正确变成非法 IR；Qwen 有一题从反例变成验证通过。提示可以局部改善，也可能引入回归。这里测量的是**相同语义信息对重新生成的影响** ，不是模型修复各自上一条错误答案的成功率。[E2]

### 6.2 应用回放：只接受有证明的候选

应用回放只根据支持范围和 Alive2 证明决定是否接受模型候选，选择时不读取保留测试结果；不满足条件时保留原程序，再对最终选用的程序独立验证。

两模型各接受 11 个候选、回退 7 个原程序，最终选用结果均为 **18/18 验证通过** 。FTD 保留 5/9 个有效优化，Qwen 保留 3/9 个。这里的 18/18 是“模型候选＋验证＋回退”的系统结果，不是模型本身的正确率。[E13]

对日常大模型编程的启发是：写清输入与副作用前提，区分语法、行为和优化目标；每次修改后使用适合该任务的验证或测试；不能确认时保留原版本。普通软件并不总有适用的形式验证器，有限测试也不能自动升级为完整证明。

## 7. 应当怎样表述工作量与结论

可以准确表述为：

> 我们围绕 LLVM IR 的语义保持设计了 18 个正式任务和 9 组机会／限制配对，在云端接入 LLVM opt 与两个固定模型。针对旧版 FTD 零验证覆盖的问题，我们修改输入和评分方式，并在预检通过后重新冻结和运行。V3 实际记录了 84 次模型调用，评分器通过 105 项验收，源码通过 22 项单元测试。我们公开了原始输出、逐题结果、反例、代码及 1,677 个证据文件。结果显示，两个模型能完成部分正确优化，但也出现了可复核的语义错误；验证与回退提高了最终采用结果的可靠性。

需要避免的表述：

- **“FTD 从 0/24 提升到 11/18，能力提升了多少。”** 两轮题目、提示和评分规则不同，不能相减。
- **“模型合法率高，就说明优化是正确的。”** 语法合法与语义正确是不同检查。
- **“有提示以后模型一定更好。”** 配对结果中既有改善，也有回归。
- **“验证加回退后的 18/18 是模型准确率。”** 其中 7 题使用了原程序。
- **“FTD 比 Qwen 更强，因为它受过编译专门训练。”** 模型基座、推理后端、训练与输入适配均不同，无法做单因素因果归因。
- **“LLVM 绝不会出错”或“Alive2 的通过结论无条件覆盖所有程序”。** 形式验证和工具实现均有范围限制；本轮也未覆盖浮点、并发、外部调用、循环和跨函数优化。[R4] [E3]

## 8. 证据目录：从结论回到原始材料

| 想核对什么 | 可直接打开的材料 |
| --- | --- |
| 实验总说明与复现入口 | [项目 README][E0]、[V3 复现说明][E7] |
| 研究问题、输入规则与正式启动门槛 | [V3 重设计协议][E3] |
| 18 道正式题、分层和机会／限制配对 | [任务清单][E6] |
| 主结果、开发集对照与共同提示 | [逐项结果表][E2]、[结构化汇总][E14] |
| 旧 FTD 零覆盖和历史记录 | [旧实验目录][E4] |
| 两模型实际生成的别名反例 | [FTD 候选][E11a]、[Qwen 候选][E11b]、[源程序][E11c] |
| 返回值相同但内存不同的例子 | [Qwen 的 v3_store_copy 案例][E12] |
| 模型输出逐条记录 | [84 次调用的原始记录][E15] |
| 验收、测试和证据文件 | [验证记录][E9]、[完整证据包与哈希清单][E10] |
| 验证后回退 | [FTD 应用回放][E13a]、[Qwen 应用回放][E13b] |
| 可用于展示的结果图 | [图表目录][E16] |

网页中的逐题评估是便于阅读的投影，完整原始执行数组、工具日志和冻结快照位于证据包中。模型权重与凭据不在公开仓库。

## 9. 参考文献

### 9.1 直接基础与模型来源

**[R1]** LATTNER C, ADVE V. LLVM: A Compilation Framework for Lifelong Program Analysis & Transformation[C]//Proceedings of the 2004 International Symposium on Code Generation and Optimization. 2004. DOI: 10.1109/CGO.2004.1281665. [LLVM 官方论文页面与 PDF](https://llvm.org/pubs/2004-01-30-CGO-LLVM.html)。用途：LLVM 框架与 SSA 背景。

**[R2]** LLVM Project. LLVM Language Reference Manual: LLVM 17.0.1 documentation[EB/OL]. [在线阅读](https://releases.llvm.org/17.0.1/docs/LangRef.html)。重点看 Data Layout、Target Triple、Pointer Aliasing Rules、Attributes 与相关指令。实验工具版本为 17.0.6；这里链接的是公开的 LLVM 17.0.1 文档页面。

**[R3]** LLVM Project. opt - LLVM optimizer: LLVM 17.0.1 documentation[EB/OL]. [在线阅读](https://releases.llvm.org/17.0.1/docs/CommandGuide/opt.html)。用途：opt 的输入、pass 和 verify 等命令说明。

**[R4]** LOPES N P, LEE J, HUR C K, LIU Z, REGEHR J. Alive2: Bounded Translation Validation for LLVM[C]//Proceedings of the 42nd ACM SIGPLAN International Conference on Programming Language Design and Implementation. 2021. DOI: 10.1145/3453483.3454030. [作者论文页及 PDF](https://web.tecnico.ulisboa.pt/nuno.lopes/pubs.php?id=alive2-pldi21)；[项目与实现](https://github.com/AliveToolkit/alive2)。重点看有界验证、refinement 与工具局限。

**[R5]** CUMMINS C, SEEKER V, GRUBISIC D, et al. Meta Large Language Model Compiler: Foundation Models of Compiler Optimization[EB/OL]. arXiv:2407.02524v1, 2024. [论文 HTML 全文](https://arxiv.org/html/2407.02524v1)；[论文页面和 PDF](https://arxiv.org/abs/2407.02524)。重点看第 2.2、3、5.3 节、表 7 和附录 B.1。

**[R6]** Meta. facebook/llm-compiler-7b-ftd 官方模型卡[EB/OL]. [在线阅读](https://huggingface.co/facebook/llm-compiler-7b-ftd)。用途：核对 FTD 的任务、模型身份和许可；官方模型权重访问可能需要授权。

**[R7]** Second State. llm-compiler-7b-ftd-GGUF 社区转换模型[EB/OL]. [社区模型页](https://huggingface.co/second-state/llm-compiler-7b-ftd-GGUF)；[本实验固定提交](https://huggingface.co/second-state/llm-compiler-7b-ftd-GGUF/tree/3255d79430715ef149898cbb88cfeb7cb3b061a1)。用途：标识实际使用的社区 F16 文件；不单凭模型页宣称其与官方原始权重数值等价。

**[R8]** HUI B, YANG J, CUI Z, et al. Qwen2.5-Coder Technical Report[EB/OL]. arXiv:2409.12186v3, 2024. DOI: 10.48550/arXiv.2409.12186. [论文页面与 PDF](https://arxiv.org/abs/2409.12186)。用途：代码模型系列及训练、评估背景。

**[R9]** Qwen. Qwen2.5-Coder-7B-Instruct 官方模型卡[EB/OL]. [模型卡](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct)；[本实验固定提交](https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct/tree/c03e6d358207e414f1eca0bb1891e29f1db0e242)。用途：核对模型身份及对话模板。

### 9.2 编译器自动生成与开发背景

**[R10]** CHANG K, WANG K, WANG M, et al. PLPilot: Benchmark an Automated Programming Language Design Framework Enabled by Large Language Models[C]//Machine Learning for Systems Workshop at NeurIPS 2023. 2023. [作者论文 PDF](https://mlforsystems.org/assets/papers/neurips2023/paper13.pdf)。用途：大模型辅助语言设计的分阶段研究。

**[R11]** LIU Y, WU Y, YANG R, et al. PassNet: Scaling Large Language Models for Graph Compiler Pass Generation[EB/OL]. arXiv:2605.29357v1, 2026. [论文页面与 PDF](https://arxiv.org/abs/2605.29357)。状态：预印本；研究深度学习计算图编译器，并非本实验的 LLVM IR 测试集。

**[R12]** ZHONG M, LYU F, WANG L, et al. ComBack: A Versatile Dataset for Enhancing Compiler Backend Development Efficiency[C]//Advances in Neural Information Processing Systems 37, Datasets and Benchmarks Track. 2024. DOI: 10.52202/079017-3567. [NeurIPS 论文页与全文](https://papers.nips.cc/paper_files/paper/2024/hash/cbc9ba6ccf2db854fc8de25a2741e021-Abstract-Datasets_and_Benchmarks_Track.html)。用途：后端数据集与任务设计。

**[R13]** ZHONG M, LV F, WANG L, et al. VEGA: Automatically Generating Compiler Backends Using a Pre-Trained Transformer Model[C]//Proceedings of the 23rd ACM/IEEE International Symposium on Code Generation and Optimization. 2025: 90–106. DOI: 10.1145/3696443.3708931. [作者项目页](https://wihn2021.github.io/vega-web/)；[CGO 会议页](https://2025.cgo.org/details/cgo-2025-papers/16/VEGA-Automatically-Generating-Compiler-Backends-Using-a-Pre-Trained-Transformer-Mode)；[出版方 DOI](https://doi.org/10.1145/3696443.3708931)。项目页可直接阅读，出版方全文访问取决于机构权限。

**[R14]** ZHONG M, SUN X, LV F, et al. BePilot: An AI Programming Assistant for Compiler Backend Development[J]. ACM Transactions on Software Engineering and Methodology, 2026, 35(6): article 151, 1–45. DOI: 10.1145/3764585. [出版方论文页](https://doi.org/10.1145/3764585)；[作者模型与复现说明](https://huggingface.co/docz1105/BePilot)。注意其方法同时涉及领域微调和 CB-Retriever；模型文件可能需要登录并接受条件。

**[R15]** ZHONG M, LV F, GENG H, et al. A Multi-Modal Retrieval-Augmented Framework for Compiler Backend Generation with LLMs[C]//2026 IEEE International Conference on Software Analysis, Evolution and Reengineering. 2026: 590–601. DOI: 10.1109/SANER67736.2026.00069. [SANER 官方会议摘要](https://conf.researchr.org/details/saner-2026/saner-2026-papers/1/A-Multi-Modal-Retrieval-Augmented-Framework-for-Compiler-Backend-Generation-with-LLMs)；[作者复现材料](https://zenodo.org/records/16876827)。方法名称为 MultiFork，但正式论文标题不含该名称；本报告依据公开会议摘要介绍，全文可通过出版方进一步核对。

## 10. 建议阅读顺序

如果只有约半小时，先读本报告第 1、2、5、6 节，再打开 [V3 中文发现与反例][E1]。想理解技术基础，可按 **LLVM IR 与 opt → Alive2 → Meta LLM Compiler 论文第 2.2、3、5.3 节** 的顺序读。[R2] [R3] [R4] [R5] 想复现或检查自己的结果，再读 [V3 协议][E3]、[任务清单][E6] 和 [完整证据目录][E10]。

[E0]: https://github.com/liucg9923/llvm-ir-semantics-lab/tree/28715138bba6448e24a842d53f4db4f0ad97b02d
[E1]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/analysis/FINDINGS.md
[E2]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/analysis/REPORT.md
[E3]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/docs/REDESIGN_V3.md
[E4]: https://github.com/liucg9923/llvm-ir-semantics-lab/tree/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/compiler-ftd-v1
[E5]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/protocol/frozen.json
[E6]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/tasks/v3/manifest.json
[E7]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/docs/V3_DEPLOYMENT.md
[E8]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/protocol/status.json
[E9]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/docs/VALIDATION.md
[E10]: https://github.com/liucg9923/llvm-ir-semantics-lab/tree/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/evidence
[E11]: https://github.com/liucg9923/llvm-ir-semantics-lab/tree/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/analysis/cases/compiler-ftd/formal/v3_write_alias
[E11a]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/analysis/cases/compiler-ftd/formal/v3_write_alias/candidate.evaluated.ll
[E11b]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/analysis/cases/qwen/formal/v3_write_alias/candidate.evaluated.ll
[E11c]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/tasks/v3/test/v3_write_alias/source.ll
[E12]: https://github.com/liucg9923/llvm-ir-semantics-lab/tree/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/analysis/cases/qwen/formal/v3_store_copy
[E13]: https://github.com/liucg9923/llvm-ir-semantics-lab/tree/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/analysis/application
[E13a]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/analysis/application/compiler-ftd/summary.json
[E13b]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/analysis/application/qwen/summary.json
[E14]: https://github.com/liucg9923/llvm-ir-semantics-lab/blob/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/analysis/summary.json
[E15]: https://github.com/liucg9923/llvm-ir-semantics-lab/tree/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/raw
[E16]: https://github.com/liucg9923/llvm-ir-semantics-lab/tree/28715138bba6448e24a842d53f4db4f0ad97b02d/results/published/controlled-v3/figures
[R1]: https://llvm.org/pubs/2004-01-30-CGO-LLVM.html
[R2]: https://releases.llvm.org/17.0.1/docs/LangRef.html
[R3]: https://releases.llvm.org/17.0.1/docs/CommandGuide/opt.html
[R4]: https://web.tecnico.ulisboa.pt/nuno.lopes/pubs.php?id=alive2-pldi21
[R5]: https://arxiv.org/html/2407.02524v1
[R6]: https://huggingface.co/facebook/llm-compiler-7b-ftd
[R7]: https://huggingface.co/second-state/llm-compiler-7b-ftd-GGUF
[R8]: https://arxiv.org/abs/2409.12186
[R9]: https://huggingface.co/Qwen/Qwen2.5-Coder-7B-Instruct
[R10]: https://mlforsystems.org/assets/papers/neurips2023/paper13.pdf
[R11]: https://arxiv.org/abs/2605.29357
[R12]: https://papers.nips.cc/paper_files/paper/2024/hash/cbc9ba6ccf2db854fc8de25a2741e021-Abstract-Datasets_and_Benchmarks_Track.html
[R13]: https://wihn2021.github.io/vega-web/
[R14]: https://doi.org/10.1145/3764585
[R15]: https://conf.researchr.org/details/saner-2026/saner-2026-papers/1/A-Multi-Modal-Retrieval-Augmented-Framework-for-Compiler-Backend-Generation-with-LLMs


