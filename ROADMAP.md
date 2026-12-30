# 16 周滚动学习路线

## 时间与目标

每周预计 10–14 小时（建议理论/论文 30%、代码 35%、实验 25%、复盘 10%）。16 周是核心能力目标，8–12 小时也可调整节奏；难点允许延长，已掌握知识可跳过。完整掌握所有扩展内容通常需要更长时间；完成核心课后继续深化，不追求按日历打卡。

每周至少形成一个独立可核查成果；学习单元编号不随日历改变。以 PROGRESS.md 为实际进度，尚未详细设计的后续课在前一单元验收后再生成。

## W01 · Python、HTTP 与 LLM API

- **理论：** Python 函数、dict/list、JSON、HTTP、messages/role、Token、temperature
- **资源：** [CS50P（Functions、Exceptions、Libraries）](https://cs50.harvard.edu/python/)；[Building Effective Agents（前半）](https://www.anthropic.com/research/building-effective-agents)
- **代码/实操：** 自己写一个兼容 API 客户端；用 mock 响应先测试，不保存密钥。
- **验收：** 能解释请求/响应结构；独立处理超时和错误；测试通过。
- **扩展（可延后）：** asyncio、流式输出

## W02 · 工具调用与 Agent Loop

- **理论：** JSON Schema、工具注册、参数验证、ReAct、状态与终止条件
- **资源：** [HF Agents Course（Unit 1）](https://huggingface.co/learn/agents-course)；[ReAct](https://arxiv.org/abs/2210.03629)
- **代码/实操：** 手写 MiniAgent：受限计算器、模拟日志查询与文本统计；实现步数上限和工具异常反馈。
- **验收：** 三项工具可调；错误参数、重复调用与终止测试；口述循环。
- **扩展（可延后）：** Toolformer

## W03 · 数学、神经网络与 PyTorch

- **理论：** 向量矩阵、导数、梯度下降、交叉熵、反向传播、tensor shape
- **资源：** [Karpathy Zero to Hero（micrograd）](https://github.com/karpathy/nn-zero-to-hero)；[3Blue1Brown 数学直觉](https://www.3blue1brown.com/)
- **代码/实操：** 手算一个梯度；写标量自动微分或线性分类器，并用 PyTorch 对照。
- **验收：** 解释链式法则；对比手算和自动梯度；训练损失下降。
- **扩展（可延后）：** 概率、KL、AdamW 深入

## W04 · Tokenizer、Embedding 与 Attention

- **理论：** BPE、embedding、QKV、softmax、因果 mask、张量维度
- **资源：** [Attention Is All You Need](https://arxiv.org/abs/1706.03762)；[LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch)
- **代码/实操：** 实现简化分词器和单头 masked attention；手算小矩阵。
- **验收：** 能解释 Q、K、V；mask 不泄露未来；形状和数值测试。
- **扩展（可延后）：** RoPE

## W05 · 从零实现 TinyGPT

- **理论：** Decoder-only Transformer、残差、归一化、MLP、next-token prediction、采样
- **资源：** [Karpathy Zero to Hero（GPT）](https://github.com/karpathy/nn-zero-to-hero)；[Stanford CS336（模型基础）](https://stanford-cs336.github.io/)
- **代码/实操：** 训练小型字符级模型，保存 checkpoint，做生成与 temperature 实验。
- **验收：** 独立画结构；报告训练/验证 loss；从 checkpoint 推理。
- **扩展（可延后）：** GPT-3

## W06 · Agent Harness 与源码阅读

- **理论：** 工作流 vs Agent、上下文工程、状态、memory、工具权限、重试
- **资源：** [Pi Coding Agent](https://github.com/badlogic/pi-mono)；[OpenAI Agents SDK](https://github.com/openai/openai-agents-python)
- **代码/实操：** 阅读一种 agent loop 源码，给 MiniAgent 加状态、事件日志、上下文预算。
- **验收：** 可解释核心调用链；上下文与故障测试；不依赖完整框架。
- **扩展（可延后）：** LangGraph

## W07 · MCP、Skills 与可靠执行

- **理论：** MCP client/server、tool discovery、skills、执行隔离、幂等与恢复
- **资源：** [MCP 官方文档](https://modelcontextprotocol.io/)；[Building Effective Agents](https://www.anthropic.com/research/building-effective-agents)
- **代码/实操：** 用 mock 数据构建一个只读 MCP 工具，按任务加载 skill，比较失败恢复。
- **验收：** 工具权限边界明确；断点/超时测试；能区分 MCP 与 function calling。
- **扩展（可延后）：** 多 Agent 调度、OpenHands

## W08 · RAG 与检索评测

- **理论：** 切片、embedding、BM25、向量检索、rerank、引用与拒答
- **资源：** [RAG 原始论文](https://arxiv.org/abs/2005.11401)；[FAISS](https://github.com/facebookresearch/faiss)
- **代码/实操：** 公开安全知识文档做小型检索问答，准备独立问答集比较关键词/向量。
- **验收：** 检索 Recall@k、引用准确性和无答案拒答有实测记录。
- **扩展（可延后）：** RAGAS

## W09 · 模型训练与对齐

- **理论：** 预训练、SFT、LoRA、偏好优化、RLHF、DPO、GRPO 基本概念
- **资源：** [HF LLM Course](https://huggingface.co/learn/llm-course)；[LoRA](https://arxiv.org/abs/2106.09685)；[DPO](https://arxiv.org/abs/2305.18290)
- **代码/实操：** 在公开小数据集对小模型做一次 LoRA 或 CPU 微型适配实验；记录前后表现。
- **验收：** 说明参数更新范围；独立测试集；不将训练 loss 当泛化能力。
- **扩展（可延后）：** QLoRA、PPO、GRPO、蒸馏

## W10 · 推理、本地部署与性能

- **理论：** 量化、KV cache、上下文长度、吞吐、延迟、显存
- **资源：** [llama.cpp](https://github.com/ggml-org/llama.cpp)；[vLLM](https://github.com/vllm-project/vllm)；[FlashAttention](https://arxiv.org/abs/2205.14135)
- **代码/实操：** 本地部署适合硬件的小模型；测量首 token 延迟与生成速度。
- **验收：** 能调用本地兼容 API；实测至少两种配置；解释性能差别。
- **扩展（可延后）：** SGLang、连续批处理、推理优化

## W11 · AI 安全基础与威胁建模

- **理论：** Security for AI、OWASP GenAI、MITRE ATLAS、信任边界、供应链、隐私
- **资源：** [OWASP GenAI](https://genai.owasp.org/)；[MITRE ATLAS](https://atlas.mitre.org/)；[NIST AI RMF](https://www.nist.gov/itl/ai-risk-management-framework)
- **代码/实操：** 针对自建 RAG + Agent 画数据流图，列威胁、可验证防御与风险优先级。
- **验收：** 标识输入、模型、检索、工具、输出各边界；用证据解释风险。
- **扩展（可延后）：** 模型投毒、对抗样本、模型隐私

## W12 · Agent / RAG / MCP 安全实验

- **理论：** 间接提示注入、工具越权、检索污染、最小权限、数据隔离与输出验证
- **资源：** [Indirect Prompt Injection](https://arxiv.org/abs/2302.12173)；[AgentDojo](https://arxiv.org/abs/2406.13352)
- **代码/实操：** 只在自建合成环境测试不受信任数据与工具权限，加入防护并对照合法任务成功率。
- **验收：** 防护前后风险与正常任务指标；证据来自真实沙盒执行。
- **扩展（可延后）：** Garak、PyRIT、Promptfoo

## W13 · AI for Security：日志与代码审计

- **理论：** 日志归因、静态分析、CWE/CVE、证据定位、误报与漏报
- **资源：** [OWASP Juice Shop](https://github.com/juice-shop/juice-shop)；[PortSwigger Academy](https://portswigger.net/web-security)
- **代码/实操：** 用合成日志和授权源码样例构建只读审计助手；结合静态工具输出验证证据。
- **验收：** 独立标注样本；准确率/召回率；报告区分事实、推断、未验证。
- **扩展（可延后）：** CTF Web/Crypto 辅助分析

## W14 · 安全 Agent 与实际工具评测

- **理论：** 工具集成、任务规划、结果校验、失败闭环、评测设计
- **资源：** [Cybench](https://arxiv.org/abs/2408.08926)；[Inspect AI](https://github.com/UKGovernmentBEIS/inspect_ai)
- **代码/实操：** 在隔离靶场运行只限授权的安全任务，保留轨迹和报告，比较两种 Harness 配置。
- **验收：** 任务集与答案独立；实际执行证据、成本、时间、成功率。
- **扩展（可延后）：** TSECBench（先核实官方版本）

## W15 · Benchmark 与消融实验

- **理论：** 基线、任务独立性、重复试验、方差、失败分类、数据污染
- **资源：** [AgentBench](https://arxiv.org/abs/2308.03688)；[τ-bench](https://arxiv.org/abs/2406.12045)；[SWE-bench](https://arxiv.org/abs/2310.06770)
- **代码/实操：** 固定模型与任务，重复比较单个 Harness 变量，记录成功率、成本、失败案例。
- **验收：** 提供可复现配置与原始轨迹；诚实报告负结果和局限。
- **扩展（可延后）：** OSWorld、CyberSecEval

## W16 · 论文复现与综合研究

- **理论：** 研究问题、方法、实验、复现、改进假设、技术表达
- **资源：** 任选 ReAct / AgentDojo / RAG 论文；从官方仓库核实版本
- **代码/实操：** 选一项论文核心方法做最小复现，整合安全研究项目并写报告。
- **验收：** 可复现实验、独立讲解和代码修改；报告证据、限制与下一步。
- **扩展（可延后）：** 深入研究方向根据成果选择

## 调整规则

- 验收按概念解释、独立代码、实验结果各 0–2 分，无证据的维度标记未测而不是猜分；至少 5/6 且每项至少 1 分才进入后续核心单元。
- 6/6 且能迁移到新任务：可合并同类内容或提前进入下一周。3–4 分：只补薄弱点再测；0–2 分：拆成更小课。未测不推进。
- 时间不足先删选修、不删核心前置及实验验收；学习窗口每周重新估算。新技术只有在能替换旧知识、解决当前项目问题或具有稳定研究价值时才纳入主线。
- 核心路线结束后再进入专题深化：训练系统、强化学习、对抗机器学习、Agent 安全、自动化安全分析、评测与研究。
