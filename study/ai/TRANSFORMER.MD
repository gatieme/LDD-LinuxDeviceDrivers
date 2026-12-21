---

title: AI
date: 2021-02-15 00:32
author: gatieme
tags:
    - linux
    - tools
categories:
        - 技术积累
thumbnail:
blogexcerpt: 虚拟化 & KVM 子系统

---

<br>

本作品采用 <a rel="license"href="http://creativecommons.org/licenses/by-nc-sa/4.0/"> 知识共享署名 - 非商业性使用 - 相同方式共享 4.0 国际许可协议 </a> 进行许可, 转载请注明出处, 谢谢合作

<a rel="license"href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt=" 知识共享许可协议 "style="border-width:0"src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png"/></a>

因本人技术水平和知识面有限, 内容如有纰漏或者需要修正的地方, 欢迎大家指正, 鄙人在此谢谢啦

** 转载请务必注明出处, 谢谢, 不胜感激 **

<br>

| 日期 | 作者 | GitHub| CSDN | BLOG |
| ------- |:-------:|:-------:|:-------:|:-------:|
| 2021-02-15 | [成坚 - gatieme](https://kernel.blog.csdn.net) | [`AderXCoding/system/tools/fzf`](https://github.com/gatieme/AderXCoding/tree/master/system/tools/fzf) | [使用模糊搜索神器 FZF 来提升办公体验](https://blog.csdn.net/gatieme/article/details/113828826) | [Using FZF to Improve Productivit](https://oskernellab.com/2021/02/15/2021/0215-0001-Using_FZF_to_Improve_Productivity)|


<br>



**-*-*-*-*-*-*-*-*-*-*-*-*-*-*-*　重要功能和时间点　-*-*-*-*-*-*-*-*-*-*-*-*-*-*-***





下文将按此目录分析 Linux 内核中 MM 的重要功能和引入版本:




**-*-*-*-*-*-*-*-*-*-*-*-*-*-*-* 正文 -*-*-*-*-*-*-*-*-*-*-*-*-*-*-***


# 1 场景
-------

华擎的 AI QuickSet WSL 旨在通过 WSL 下的自动 ROCm 设置以及安装/配置流行的 AI 软件包以在 WSL+ROCm 下加速执行, 从而轻松"在 Windows 上运行 Linux AI 应用程序". 参见 [phoronix, 2025/09/15, ASRock AI Quickset WSL Aims To Make It Easier Running ROCm + AI Linux Apps On Windows](https://www.phoronix.com/news/ASRock-AI-QuickSet-WSL)


[知乎--机器之心--跟不上、读不完? 上万篇顶会论文, 这个工具一键分析](https://zhuanlan.zhihu.com/p/1968619277394346770)

[AI Engineer, Step by step guide to becoming an AI Engineer in 2026](https://roadmap.sh/ai-engineer)

# 2 模型
-------


## 2.1 模型结构
-------


[2025 年大模型与 Transformer 架构: 重塑 AI 未来的科技革命](https://blog.csdn.net/lifetragedy/article/details/146948744)

[Mamba 详细介绍和 RNN、Transformer 的架构可视化对比](https://blog.csdn.net/deephub/article/details/136250003)

[机器之心 - 盘一盘, 2017 年 Transformer 之后, LLM 领域的重要论文](https://www.jiqizhixin.com/articles/2025-06-29-4)



| 编号 | 结构 | 描述 |
|:---:|:---:|:----:|
|  1  | Transformer | NA |
|  2  | Mamba | 线性复杂度的新星 <br>Mamba 利用结构化空间状态对偶 (SSD/Structured Space-State Duality) 构建了一个稳健的理论框架, 使得原本为 Transformer 开发的算法和系统优化技术能够迁移应用于 SSM. Mamba 架构以其线性增长的低计算开销和硬件感知型算法, 在处理长序列数据方面表现出色, 显著提升了计算速度和性能. 与 Transformer 相比, Mamba 的计算开销随序列长度线性增长, 这使得它能够处理更长的文本序列, 同时大幅降低计算成本.<br> 在 A100 GPU 上, Mamba 使用扫描进行循环计算, 能够将计算速度提升 3 倍. 不过, Mamba 架构也存在一些问题, 如记忆丢失、难以泛化到不同任务、在复杂模式方面的表现不及基于 Transformer 的语言模型等. |
|  3  | RWKV | RNN 变体的新突破 <br>RWKV 是循环神经网络 (RNN) 的一个创新变体. 它的架构由一系列堆叠的残差块组成, 每个残差块包含具有循环结构的时间混合 (time-mixing) 和通道混合 (channel-mixing) 子块. RWKV 采用了动态状态演化(Dynamic State Evolution), 具备恒定的显存占用、恒定的推理生成速度以及 "无限" 的上下文长度, 完全不含自注意力机制.<br> 然而, RWKV 基底模型对提示词(prompt) 的格式非常敏感, 提示词的格式对生成结果有较大影响. 并且由于架构设计的原因, RWKV 模型在需要回顾的任务上表现较弱. |
|  4  | Hyena | 高效低复杂度的全新尝试 <br>Hyena 由两个高效的二次基元递归定义的算子, 交织隐式参数化的长卷积和数据控制的门控组成, 构建了一个高效、灵活且计算复杂度低的注意力替代算法. Hyena 的时间复杂度为 O(n*log(n)), 远低于 Transformer 的 O(n²).<br> 在实际应用中, Hyena 能够显著缩小与注意力机制的差距. 当序列长度为 64K 时, Hyena 算子的速度是高度优化注意力的 100 倍. 不过, Hyena 运算不支持 Mas, , 这使得使用 Hyena 架构进行生成式预训练建模时不够灵活. |
|  5  | Difussion | Difussion Language Model  |


### 2.1.1 Transformer
-------




| 编号 | 日期 | 模型 | 团队 | 详情 |
|:---:|:---:|:----:|:---:|:----:|
|  1  | 2025/08/12 | [Lumina-mGPT 2.0](https://github.com/Alpha-VLLM/Lumina-mGPT-2.0) | 上海人工智能实验室 | [Lumina-mGPT 2.0: Stand-Alone AutoRegressive Image Modeling](https://arxiv.org/pdf/2507.17801), 上海人工智能实验室等团队提出 Lumina-mGPT 2.0, 一款独立的、仅使用解码器的自回归模型, 统一了包括文生图、图像对生成、主体驱动生成、多轮图像编辑、可控生成和密集预测在内的广泛任务. 参见 机器之心报道 [机器之心 - 自回归模型华丽复兴, 媲美顶尖扩散模型](https://www.jiqizhixin.com/articles/2025-08-12). |

#### 2.1.1.1 模型汇总
-------

[Mooncake: Kimi's KVCache-centric Architecture for LLM Serving](https://arxiv.org/abs/2407.00079)
[如何利用 Kimi 解读 Kimi 的 KVCache 技术细节](https://blog.csdn.net/kunpengtingting/article/details/140202126)

[Attention is All you Need 全文翻译](https://zhuanlan.zhihu.com/p/682007654)
[Transformer 架构自然语言处理文献综述](https://book.douban.com/review/15817600)
[Transformer models: an introduction and catalog](https://arxiv.org/abs/2302.07730)


[大模型思维链 (Chain-of-Thought) 技术原理](https://www.zhihu.com/tardis/bd/art/629087587)
[【LLM 系列 - 07】Chain-of-Thought Prompting Elicits Reasoning in Large Language Models](https://zhuanlan.zhihu.com/p/616838483)
[LLM 之 Prompt 工程技能总结](https://zhuanlan.zhihu.com/p/692618896)


[LLMs-Agent 论文: PAL, 2023, Luyu Gao et al., CMU](https://zhuanlan.zhihu.com/p/664408840)


[LLM 自省系列 (1)ReAct: Synergizing Reasoning and Acting in Language Model](https://zhuanlan.zhihu.com/p/650686547)
[[论文笔记]REACT: SYNERGIZING REASONING AND ACTING IN LANGUAGE MODELS](https://blog.csdn.net/yjw123456/article/details/139102046)


[大语言模型宇宙 - 大模型架构配置概况](https://github.com/mannaandpoem/AGIDreamFactory)

#### 2.1.1.2 云侧大模型
-------


#### 2.1.1.3 端侧大模型
-------

| 编号 | 模型 | 团队 | 详情 | 实例 |
|:----:|:----:|:---:|:---:|:---:|
|  1  | Apple Intelligence | Apple | [Apple Intelligence Foundation Language Models](https://arxiv.org/abs/2407.21075), [苹果 Private Cloud Compute: 云端 AI 隐私技术的新前沿 (翻译版)](https://zhuanlan.zhihu.com/p/703584080) |
|  2  | Gemma-2-2B | Google DeepMind | NA | NA | [aistudio.google](https://aistudio.google.com/app/prompts/new_chat?model=gemma-2-2b-it), [HuggingFace](https://huggingface.co/collections/google/gemma-2-2b-release-66a20f3796a2ff2a7c76f98f), [HuggingFace/mlc-ai](https://huggingface.co/spaces/mlc-ai/webllm-simple-chat), [mlc-ai/deploy/android](https://llm.mlc.ai/docs/deploy/android.html)
|  3  | Phi-2 | NA | NA | NA |
|  4  | MiNiCPM-2B | NA | NA | NA |
|  5  | Qwen2-1.5B | NA | NA | NA |


### 2.1.2 Mamba
-------


### 2.1.3 RWKV
-------


### 2.1.4 Hyena
-------


### 2.1.5 Difussion
-------


[Diffusion LLMs (dLLMs): Introducing a New Generation of LLMs](https://markovate.com/diffusion-llms)

[近500页史上最全扩散模型修炼宝典, 宋飏等人一书覆盖三大主流视角](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2650998605&idx=2&sn=84f6cb3603ca32053d0e2d84027bdf2c&poc_token=HD-2BWmje61whwOTJBJqElN1O1DNsNJpYNxbUqu3)

| 编号 | 日期 | 模型 | 团队 | 详情 |
|:---:|:---:|:----:|:---:|:----:|
|  1  | 2025/02/14 | [LLaDA-8B](https://ml-gsai.github.io/LLaDA-demo) | ml-gsai | 参见论文 [Large Language Diffusion Models](Large Language Diffusion Models](https://arxiv.org/abs/2502.09992), [论文 | 2025 | 论文综述: 大型语言扩散模型(LLDM)](https://mp.weixin.qq.com/s/W8lLo6BI1xKkj_1HfiH5pg) |
|  2  | 2025/03/02 | [Mercury](https://www.inceptionlabs.ai/introducing-mercury) | Inception Labs | [扩散模型驱动的下一代 LM 范式: Diffusion LLM - Mercury, “飞一般的生成速度”](https://zhuanlan.zhihu.com/p/26844666590) |
|  3  | 2025/03/06 | GIDD | NA | [Generalized Interpolating Discrete Diffusion](https://arxiv.org/abs/2503.04482), [AI 自我纠错, Diffusion 超越自回归！质量提升 55%, 已达理论证据下界](https://mp.weixin.qq.com/s/pu2NmYixfwZq94qFDBZ_YQ) |
|  4  | 2025/03/12 | [BD3-LMs](https://m-arriola.com/bd3lms/) | Cornell Tech | 论文 [Block Diffusion: Interpolating Between Autoregressive and Diffusion Language Models](https://arxiv.org/abs/2503.09573), [爆火 Block Diffusion 引发 LLM 架构变革? 自回归 + 扩散模型完美结合 | ICLR 2025](https://zhuanlan.zhihu.com/p/32576344984) |
|  5  | 2025/04/02 | [Dream-7B](https://hkunlp.github.io/blog/2025/dream/) | University of Hong Kong<br>Huawei Noah’s Ark Lab | 参见 GitHub [HKUNLP/Dream](https://github.com/HKUNLP/Dream) |
|  6  | 2025/04/12 | [D1](https://dllm-reasoning.github.io) | UCLA<BR>Meta AI | [dllm-reasoning/d1](https://github.com/dllm-reasoning/d1), 参见论文 [d1: Scaling Reasoning in Diffusion Large Language Models via Reinforcement Learning](https://arxiv.org/abs/2504.12216) |
|  7  | 2024/10/24 | [SMDM](https://github.com/ML-GSAI/SMDM) | ML-GSAI | [Scaling up Masked Diffusion Models on Text](https://arxiv.org/abs/2410.18514) |
|  8  | 2024/10/24 | [Seed Diffusion](https://seed.bytedance.com/seed_diffusion) | ML-GSAI | [技术报告](https://lf3-static.bytednsdoc.com/obj/eden-cn/hyvsmeh7uhobf/sdiff_updated.pdf)<br>[项目地址](https://seed.bytedance.com/seed_diffusion)<br>[体验链接](https://studio.seed.ai/exp/seed_diffusion)<br>[量子位 - 字节 Seed 发布扩散语言模型, 推理速度达 2146 tokens/s, 比同规模自回归快 5.4 倍](https://qbitai.com/2025/08/316722.html) |
|  9  | 2025/08/08 | [DAEDAL](https://github.com/Li-Jinsong/DAEDAL) |[Beyond Fixed: Variable-Length Denoising for Diffusion Large Language Models](https://arxiv.org/abs/2508.00819) | 当前 DLLM 存在着在推理时必须采用预设固定长度的限制, 对于不同任务都需要专门调整才能达到最优效果.<br> 为了解决这一本质的问题, 香港中文大学 MMLab, 上海 AI 实验室等提出 DAEDAL, 赋予 DLLM 可以根据问题的具体情况自主调整回答长度的能力, 弥补了 DLLM 与自回归 LLM 的关键差距, 为更灵活、高效、强大的扩散大语言模型打下了基石.<br>DAEDAL 作为一种 Training Free 的去噪策略, 从一个统一且很短的初始长度开始, 让模型根据自己的需求在生成中调节长度, 动态扩展, 达到了和现有去噪策略在每个评测基准上精心调整生成长度得到的最佳性能相当的表现, 有时甚至更胜一筹. 参见 [机器之心 -- 扩散 LLM 推理新范式: 打破生成长度限制, 实现动态自适应调节](https://www.jiqizhixin.com/articles/2025-08-08-5). |
|  10 | 2025/08/14 | [Discrete Diffusion Forcing(D2F)](https://arxiv.org/abs/2508.09192) | 上海交通大学 DENG Lab 联合 UCSD | [D2F: 首个推理速度超过自回归的开源扩散语言模型](https://zhuanlan.zhihu.com/p/1939283118306604733) |
|  11 | 2025/09/14 | [LLaDA-MoE-7B](https://huggingface.co/inclusionAI/LLaDA-MoE-7B-A1B-Base) | 蚂蚁&人大 | [扩散语言模型也有 MoE 版本了！蚂蚁&人大从头训练 LLaDA-MoE, 即将完全开源 ｜ 机器之心](https://www.bestblogs.dev/article/e6ee1e), LLaDA-MoE 有两个版本: 基础模型版 LLaDA-MoE-7B-A1B-Base 和指令微调版 LLaDA-MoE-7B-A1B-Instruct. |
|  12 | 2025/10/12 | [RND1-Base](https://github.com/RadicalNumerics/RND1) | Radical Numerics | RND1-Base 是 Radical Numerics 团队开发的 30B 参数扩散语言模型, 通过预训练的AR 模型转换生成扩散模型, 突破了传统扩散模型需要从零训练的局限. 采用稀疏混合专家模型架构, 由 3B 激活参数组成, 通过预训练的 AR 模型转换而来, 并在持续训练中累积了 500B 个 token 数据. 该模型在生成效果上实现了完整的扩散行为, 并同步开源了训练配方、推理代码及样例输出. |
|  13 | 2025/11/23 | [dLLM: Simple Diffusion Language Modeling](https://github.com/ZHZisZZ/dllm) | 伯克利与 UIUC 团队基于自研的扩散语言模型工具 dLLM, 做了一个简单的实验: 让 BERT 通过离散扩散学会对话. 结果远超预期 —— 无需生成式预训练, 仅约 50 GPU 小时的监督微调, ModernBERT-large-chat-v0(0.4B 参数)在多项任务中的表现已逼近 Qwen1.5-0.5B, 证明「离散扩散 + 轻量级指令微调」即可赋予经典 BERT 强生成能力, 为社区提供了真正高效、低成本的方案. [项目报告](https://wandb.ai/asap-zzhou/dllm/reports/dLLM-BERT-Chat--VmlldzoxNDg0MzExNg), [项目模型](https://huggingface.co/collections/dllm-collection/bert-chat). 参见 [微信公众号-机器之心-通用的 dLLM 开发框架, 让 BERT 掌握扩散式对话](https://mp.weixin.qq.com/s?__biz=MzA3MzI4MjgzMw==&mid=2651003281&idx=3&sn=96891b328d3f36ae61a94cc85af6bf84&poc_token=HLT_Jmmjho01GZClV-kVzqxtwq5txGcA1IF8hj23) |
|  14 | 2026/01/15 | DLCM | 字节 Seed | [Dynamic Large Concept Models: Latent Reasoning in an Adaptive Semantic Space](https://arxiv.org/abs/2512.24617) 将大模型的推理单位从 token(词) 动态且自适应地推到了 concept(概念) 层级. [字节Seed: 大概念模型来了, 推理的何必是下一个token](https://www.qbitai.com/2026/01/366544.html). |
|  15 | 2026/04/15 | [Generative Refinement Networks for Visual Synthesis](ttps://arxiv.org/abs/2604.13030) | 扩散模型虽然生成质量高, 但不够智能. 它对所有样本, 无论复杂与否, 都分配相同的迭代步数, 缺乏自适应能力.<br>自回归模型: 通过似然估计, 天然具有复杂度感知能力. 但一方面, 受限于离散 token 化, 存在严重的信息损失. 另一方面, 存在误差累计和误差传播的问题, 早期错误无法修正, 于是越错越离谱. 论文中 GRN 则是对二者的扬长补短, 同时兼顾全局精调和内容复杂度感知. 其核心架构包括三个部分: ① 层次二叉树量化(HBQ), ② 全局精炼网络(GRN), ③ 复杂度感知采样. 参见 [2026/05/13, 量子化--挑战扩散自回归统治！字节提出视觉生成第三种路线, 让模型像人类一样边画边改](https://www.qbitai.com/2026/05/416978.html)
|  16 | 2026/05/18 | [chiennv2000/orthrus](https://github.com/chiennv2000/orthrus) | NA | 打破 LLM 自回归顺序生成的瓶颈, 用双架构扩散模型实现并行 token 生成, 在保证输出完全无损的前提下将推理速度提升 4-7.8 倍. Orthrus 给现有的 LLM 加了一个扩散解码的"并行视图". 两个视图读同一份 KV 缓存, 不需要重复存上下文, 内存开销可以忽略. 基座模型冻结不动, 只微调 16% 的参数就能跑起来. 实测在 Qwen3 的三个尺寸上平均加速 4-5 倍, 最高 7.8 倍. 比投机解码的接受率更高, 比别的扩散语言模型在数学推理等任务上没有精度损失. |


| 编号 | 日期 | 框架 | 团队 | 详情 |
|:---:|:---:|:----:|:---:|:----:|
|  1  | 2025/10/09 | [dInfer: An Efficient Inference Framework for Diffusion Language Models](https://arxiv.org/abs/2510.08666) | 蚂蚁集团 | dInfer 是一个用于 dLLM 推理的高效且可扩展的框架.  将推理管道分解为四个模块化组件--模型、扩散迭代管理器、解码策略和 KV 缓存管理器--并为每个组件集成了新颖的算法以及系统级优化. 通过算法创新和系统增强的结合, dInfer 在不影响 LLaDA-MoE 输出质量的情况下实现了显着的效率提升. 与以前的系统相比, dInfer 比  Fast-dLLM 更快, 同时保持相似的模型性能. 即使与采用最新 vLLM 推理引擎高度优化的自回归(Autoregressive, AR)模型(激活参数和性能相当) QWen2.5-3B 相比, dInfer 仍然能加速. 代码开源 [inclusionAI/dInfer](https://github.com/inclusionAI/dInfer). |
|  2  | 2025/07/03 | [Fast-dLLM: Training-free Acceleration of Diffusion LLM by Enabling KV Cache and Parallel Decoding](https://arxiv.org/abs/2505.22618) | NVIDIA 联合香港大学、MIT | 通过创新的分块KV缓存和置信度感知并行解码技术, 无需训练即可实现扩散模型 27.6 倍推理加速, 同时保持生成质量损失小于 2%, 为实时交互和长文本生成场景带来突破性解决方案.<br>1. 分块 KV 缓存(Block-Wise KV Cache): 激活重用率超 90% 的双向加速.<br>2. 置信度感知并行解码(Confidence-Aware Parallel Decoding). [博客](https://nvlabs.github.io/Fast-dLLM), [代码](https://github.com/NVlabs/Fast-dLLM) |


### 2.1.6 JEV
-------

[2026/09/22, 苏乐 @ai_suxiaole, Jev与你有什么关系? 它提供了一套AI工作流拆分法](https://x.com/ai_suxiaole/status/2102337405508616441)
[2026/09/23, 蓝哥AI @0xlangeai, 用 Jev 管理 X 书签](https://x.com/0xlangeai/status/2102339022043668855)
[2026/09/28, yibie @yibie, 有人把 Jev 开源复刻了, 还给出了「自己微调」的完整闭环](https://x.com/yibie/status/2104523904932831359)
[2026/09/21, 小码哥 @xmglab, Jev 接入 Claude Code、Codex 保姆级教程: 让你的 Coding Agent 决策能力直接起飞！](https://x.com/xmglab/status/2101932146416075073)
[2026/09/20, yibie @yibie, 实测: Jev 与 Laya 对比, 以及测试两者级联方案](https://x.com/yibie/status/2101553680889598094)

[](https://jevable.com)

[Awesome Jev ZH](https://github.com/yzfly/awesome-jev-zh)
[](https://github.com/v-modal/awesome-jev-tools) 把围绕 Jev 决策模型做的公开项目整理到了一起, 给 AI agent 加路由、加关卡的现成思路都在里面. awesome-jev-tools 光“基础设施、SDK 和集成”一类就收了 250 条, 分类与路由 109 条, 验证与护栏 98 条, 代理决策 80 条.

[](https://github.com/heyjunpenn/awesome-jev) 在 GitHub 上从头翻到尾, 心里真有点顶不住: 页面上几乎满眼都是 Jev, 而 Awesome Jev 这份清单, 干脆把这股热劲一网全收了进来. 先亮几组数: 1️⃣ 640 个开源项目, 清一色拿 Jev 做出来的2️⃣ 横跨 11 个类别、27 种语言3️⃣ 单是 9 月 22 日这一天, 就补进了 110 个, 它不玩虚的: 每个项目都写明白 Jev 替你接下了哪个判断, 后头还缀着证据链接, 不是光喊口号.

[](https://github.com/markrussinovich/venn-vdm), venn, 首个向量决策模型, 就像一个决策/经验哈希表或反应快速路径🤯这个, 结合特定类型的记忆(记忆向量空间的谱系), 可以实现神奇的用例/可能性. venn 的作者提供了一个基于仅 vdm 和 play-action 记忆的 doom 游戏玩法演示. 超级兴奋地看到最近不同碎片正在成为一个真实世界智能实体/物理代理的组成部分.

[2026/11/21, 福叔 @fngly343149, 一个 Rust 命令行能把二十多个决策模型拉到本地跑, 还要不要给云端按次付费? ](https://github.com/ollaya-dev/ollaya) ollaya 做的本地决策模型服务, 一条命令拉模型: snap 最多 26 个选项、jevk5 最多 16 个、jeb 有 4B 和 27B、decider 有 0.8B 到 4B; 🔹 RTX 5090 桌面跑 0.13.0, 之后 0.14 到 0.19 六个版本改实现, MCP 在 Claude Code 和 Cursor 一键可用; 🔹 输出带校准概率, 一次决策几百 token, 本地跑不按调用计费; 做 agent 路由和分类的人, 省的是每次问云端那点固定开销. 判断: 高频二选一的场景值, 低频用云端更省心.

## 2.2 稠密模型与稀疏模型
-------


### 2.2.1 MoE
--------


MoE(Mixed Expert Models), 即混合专家模型, 首次在 1991 年的论文 [Adaptive Mixture of Local Experts](https://www.cs.toronto.edu/~hinton/absps/jjnh91.pdf) 提出 MoE.

[群魔乱舞: MoE 大模型详解](https://www.zhihu.com/tardis/bd/art/677638939)

[【论文阅读】MOE, 《OUTRAGEOUSLY LARGE NEURAL NETWORKS: THE SPARSELY-GATED MIXTURE-OF-EXPERTS LAYER》](https://blog.csdn.net/bylander/article/details/138139345)

[【论文速读】MOD, 《Mixture-of-Depths: Dynamically allocating compute in transformer-based language models》](https://blog.csdn.net/bylander/article/details/139536003)

[Mixture of Depths 论文解读](https://zhuanlan.zhihu.com/p/691324301)

[OLMoE](https://github.com/allenai/OLMoE)

[Awesome MoE LLM Inference System and Algorithm](https://github.com/MoE-Inf/awesome-moe-inference/)

[The Ultimate MoE Training Handbook, How to train a Mixture-of-Experts model at scale, setting by setting, with the runs that back each choice](https://huggingface.co/spaces/huggingface/moe-blogpost) 头部的开源模型基本都是 MOE 大模型, 但这些经验基本没有完全公开里面的细节. 而 huggingface LLM 团队 [Nouamane Tazi @Nouamanetazi](https://x.com/Nouamanetazi) 等人他们花费了800k GPU 小时自己运行实验, 并在刚刚开放的一个《终极MOE大模型训练手册》补齐了这个缺口！ [中文版, MoE 训练终极手册](https://huggingface.co/spaces/fat-pig/moe-blogpost-zh#s-1)

#### 2.2.1.1 MoE 结构
-------


| 编号 | 日期 | 模型/论文 | 团队 | 详情 |
|:---:|:---:|:---------:|:---:|:----:|
|  1  | 2025/03 | [Mixture of Lookup Experts](https://arxiv.org/abs/2503.15798) | NA | 由于 MoE 会动态选择 experts, 因此所有 EA 都需要加载到 VRAM 中. 它们的大参数大小仍然限制了部署, 而卸载 (仅在需要时将专家加载到 VRAM) 会显著增加推理延迟. 为了解决这个问题, 我们提出了 Mix of Lookup Experts(MoLE), 这是一种新的 MoE 架构, 在通信和 VRAM 使用方面都非常高效. 在 MoLE 中, 专家在训练期间是前馈网络(FFN), 将嵌入层的输出作为输入. 在推理之前, 这些专家可以重新参数化为查找表(LUT), 该查找表根据输入 ID 检索专家输出, 并卸载到存储设备. 因此, 我们不需要在推理过程中执行专家计算. 相反, 我们根据输入 ID 直接检索 EA 的计算结果并将其加载到 VRAM 中, 因此由此产生的通信开销可以忽略不计. 实验表明, 在相同的 FLOPs 和 VRAM 使用量下, MoLE 实现了与密集模型相当的推理速度, 并且在专家卸载的情况下明显快于 MoE, 同时保持与 MoE 相当的性能. |
|  2  | 2025/09 | [Qwen3-Next](https://huggingface.co/collections/Qwen/qwen3-next-68c25fd6838e585db8eeea9d) | 阿里 | [全新MoE架构！阿里开源Qwen3-Next, 训练成本直降9成](https://www.jiqizhixin.com/articles/2025-09-12-2), 其模型结构相较 4 月底推出的 Qwen3 的 MoE 模型新增了多种技术并进行了核心改进, 包括混合注意力机制、高稀疏度 MoE 结构、一系列提升训练稳定性的优化, 以及提升推理效率的多 token 预测(MTP)机制等. |
|  3  | 2025/10 | [Expert-as-a-Service: Towards Efficient, Scalable, and Robust Large-scale MoE Serving](https://arxiv.org/abs/2509.17863) | NA | MoE 中的专家调用是动态稀疏的, 哪个专家被激活取决于输入内容, 在不同的工作负载下被激活的分布有很大区别. 固定的专家映射和资源分配策略难以适应这种波动. 某些专家所在 GPU 因频繁命中而过载, 而其他专家节点长期闲置, 造成资源利用低下. 通过观察, 作者发现这些问题其实有共同的根本原因: 整个系统被当作一个庞大的 "有状态整体" 去管理. 事实上, 专家层本质上是无状态的, 它对输入执行纯函数计算, 不依赖历史上下文. 作者利用这一特性, 将专家层的计算抽象为独立的无状态服务, 与维护 KV 缓存的 Attention 前端解耦部署. 尽管近期也有研究尝试解耦 Attention 层与专家层、按不同组件拆分部署, 但仍未根本解决伸缩僵化、大规模容错等问题. 为此, 本文作者提出了一种全新的 MoE 模型推理系统——Expert-as-a-Service(EaaS), 旨在通过架构层面的创新来提升大规模 MoE 推理的效率、扩展性和鲁棒性. 参见 [知乎--机器之心--为MoE解绑: 全新「专家即服务」推理架构发布, 超细粒度扩展锐减37.5%成本](https://zhuanlan.zhihu.com/p/1961085349108364663) |


#### 2.2.1.2 MoE 专家提前预测
-------

| 编号 | 日期 | 模型/论文 | 团队 | 详情 |
|:---:|:---:|:---------:|:---:|:----:|
| 1 | 2026/12/08 | [How Predictable Is Expert Routing in MoE Models?](https://arxiv.org/abs/2612.13265)<br>[How Predictable Is Expert Routing in MoE Models?](https://daizedong.github.io/posts/2026/12/moe-routing-predictability) | NA | [Code and results](https://github.com/DaizeDong/moe-routing-predictability), [Trained predictors](https://huggingface.co/DaizeDong/moe-routing-predictors), [Prompts](https://huggingface.co/datasets/DaizeDong/moe-routing-predictor-prompts), [2026/12/08, Daize Dong @DaizeDongCS, 一个模型未来的计算, 有多少已经由其过去决定了? ](https://x.com/DaizeDongCS/status/2130308620739023332) |


### 2.2.2 稀疏化
-------

[【ICDE 2022】阿里发布稀疏模型训练框架 HybridBackend, 单位成本下训练吞吐提升至 5 倍](https://blog.csdn.net/weixin_48534929/article/details/124661176)


#### 2.2.2.1 动态剪枝
-------

##### 2.2.2.1.1 Dense 模型减枝方案
-------

| 编号 | 技术 | 团队 | 介绍 |
|:---:|:----:|:---:|:---:|
|  1  | [D-LLM: A Token Adaptive Computing Resource Allocation Strategy for Large Language Models](https://blog.csdn.net/paixiaoxin/article/details/145521305) | Huawei | 本文提出了一种名为 D-LLM 的新型动态推理机制, 旨在为大型语言模型 (LLMs) 自适应地分配计算资源. 当前, LLMs 对每个词元的处理是等同的, 但作者认为并非所有词语都同等重要, 某些词语在简单问题中并不需要过多的计算资源. D-LLM 通过为每个 Transformer 层设计动态决策模块, 决定是否执行或跳过该层, 从而提高推理速度. 此外, 本文还提出了一种有效的驱逐策略, 以解决跳过层时 KV 缓存缺失的问题. 实验结果表明, D-LLM 在问答、摘要和数学解题任务中可减少高达 45% 的计算成本和 KV 存储, 在常识推理任务中可减少 50%, 且性能未受影响. |
|  2  | [Mixture-of-Recursions: Learning Dynamic Recursive Depths for Adaptive Token-Level Computation](https://arxiv.org/abs/2507.10524) | KAIST、谷歌 DeepMind 等 | 提出了一种在统一的架构中, MoR 同时实现了三种效率优化 <br>1. 参数共享: 通过共享权重压缩参数量, 减小模型体积, 如同让模型学会 "一法通、万法通";<br>2. 自适应计算: 不对所有 token 一视同仁, 让模型根据任务的难易度动态调整计算量 (推理时递归的深度), 好比 "好钢用在刀刃上", 通过小型路由器, 会为每个 token 的隐藏状态打分, 仅高分 token 的会继续循环, 其余的则提前退出. 简单 Token(比如标点, 常见字" 的 "," 在 "等) 仅需单次递归即可推出, 复杂 Token(比如数学符号, 专业术语等)会递归多层进行计算, 通过动态路由机制, MoR 让模型真正实现了「千人千面」的计算: 每个 Token 都能根据自己的实际需求, 获得恰到好处的「思考」深度, 从而大幅削减了不必要的计算开销.<br>3. 通过智能缓存减少内存开销: KV 缓存是 Transformer 推理时的内存大户, 尤其是在处理长序列和进行大批量推理时. 在动态深度模型中, 由于 Token 可能在不同深度退出, 如何确保缓存的一致性和效率, MoR 设计了两种针对性的 KV 缓存策略, 为不同的部署场景提供了灵活的选择. 无论是追求极致精度与批处理量, 还是追求极致内存节省与预填充速度, MoR 都能提供相应的优化方案.<br>[知乎 - 新智元 - Transformer 终结者！谷歌 DeepMind 全新 MoR 架构问世, 新一代魔王来了](https://zhuanlan.zhihu.com/p/1929192855898951941)<br>[知乎 - tomsheep-MoR: 共享 + 路由 + 缓存, 递归混合模型为 LLM 瘦身](https://zhuanlan.zhihu.com/p/1929159784982086816)<br>[知乎 - 北方的郎 - 混合递归(MoR): 让大模型“量体裁衣”, 为每个词元智能分配思考深度](https://zhuanlan.zhihu.com/p/1929175581800506290)<br>[github/mixture_of_recursions](https://github.com/raymin0223/mixture_of_recursions) |
|  3  | [CLONE: Customizing LLMs for Efficient Latency-Aware Inference at the Edge](https://arxiv.org/abs/2506.02847) | 澳门大学 | 边缘设备通常存在存储空间有限、计算能力弱等问题, 导致无法直接运行复杂语言模型. CLONE (Customizing LLMs for Efficient Latency-Aware Inference at the Edge) 是 澳门大学 团队开发的一种算法 - 硬件协同设计系统, 旨在解决在边缘设备上部署大型语言模型 (LLMs) 时面临的存储、计算资源限制问题. 该系统通过优化模型结构和硬件加速器设计, 平衡了延迟、能耗与模型精度, 并已在两种通用边缘平台上进行验证. 技术方案包括:<br>1. 硬件感知的模型剪枝优化: 通过剪枝、量化等技术减少模型体积和计算复杂度, 同时保持模型性能.<br>2. 硬件加速: 采用 28nm 工艺的专用硬件加速器, 进一步提升运算效率.<br>3. 在线延迟感知推理: 在算法层面融入实时优化和能量管理机制, 确保在低延迟场景中稳定运行. 使用基于请求的 MoE 路由器动态配置 Lora, 通过层间 DVFS 有效优化能效. |

##### 2.2.2.1.2 MoE 模型减枝方案
-------


| 编号 | 技术 | 团队 | 介绍 |
|:---:|:----:|:---:|:---:|
| 1 | [2025/01/03, Instruction-Following Pruning for Large Language Models](https://arxiv.org/abs/2501.02086) | Apple AI/ML(Bairu Hou, UC Santa Barbara) | IFPruning 用一个 302M 的稀疏预测器读用户指令, 为待剪枝 LLM 的每一层 FFN 动态生成可微 top-k 掩码, 在解码开始前一次性选定并缓存为稠密子网络. 把 9B LLM 剪到 3B 激活后, 性能逼近 9B 稠密模型、超过 3B 稠密模型 5–14 个百分点, TTFT 降低 57%、比同等激活量的 MoE 快约 5 倍——专为 on-device 推理设计. [IFPruning-Implementation](https://github.com/MiicheYang/IFPruning-Implementation) |
| 2 | [CED-MoE: Reversible Service Tiers from Frozen Expert Routers](https://arxiv.org/abs/2611.34983) | NA | 【新AI论文】AI只调用所需的专家. CED-MoE不改变现有MoE的权重, 而是动态调整专家数量. 在Qwen3-30B-A3B的GSM8K测试中, 调用次数减少60.8%, 正确率从94.54%降至91.43%. Prefill阶段最高提速1.44倍. 不重新归一化是关键. |
| 3 | [czhou578/prune-moe-kit](https://github.com/czhou578/prune-moe-kit) | [2026/11/29, Wei @wei_wang, NVIDIA 论坛用户放出的 prune-moe-kit 可以按你自己的使用记录剪掉 MoE 模型里从没被激活的冷专家、无需重训或蒸馏, 让 DeepSeek V4 Flash 和 Qwen3.6-35B-A3B 在一台 DGX Spark 上同时跑起来, 代价是生僻任务可能掉点, 且目前只是单机、三模型的概念验证. ](https://x.com/wei_wang/status/2127028062537576480), 原帖 [Simplified Pipeline for Pruning MoE Models on DGX Spark](https://forums.developer.nvidia.com/t/simplified-pipeline-for-pruning-moe-models-on-dgx-spark/390339), 作者长文 [2026/11/26, prune-moe-kit: One pipeline from two prunes by hand](https://czhou578.github.io/blog/2026/11/26/prune-moe-kit.html)


#### 2.2.2.2 弹性推理
-------

| 编号 | 技术 | 团队 | 介绍 |
|:---:|:----:|:---:|:---:|
|  1  | [Matryoshka Representation Learning](https://arxiv.org/abs/2205.13147) | RAIVNLab | 取 embedding 的前 n 维作为降维后的 embedding, 并分别计算 loss 最后累加, 从而让模型把重要特征集中在 embedding 的头部. 代码 [RAIVNLab/MRL](https://github.com/RAIVNLab/MRL), 参见 [CSDN--爱编程真是太好了--揭秘2025 OpenAI LLM的黑科技](https://blog.csdn.net/u012526436/article/details/148720737). |
|  2  | [MatFormer: Nested Transformer for Elastic Inference](https://www.yiyibooks.cn/arxiv/2310.07707v1/index.html) | Google | MatFormer是一种新颖的"嵌套式" Transformer 架构, 其核心目标是实现极致的推理弹性. 它通过一次性的训练, 生成一个通用的"母体"模型, 并能从中免费、即时地提取出成百上千个规模更小、性能卓越且功能完整的子模型, 彻底改变了传统"为每个场景单独训练一个模型"的低效模式. 采用了 Matryoshka Representation Learning 的类似思想, MatFormer 思路类似, 实现 PLE(Per-Layer Embeddings) 技术, 把 FFN 层的激活值采用类似的思路进行训练, 该模型采用学习残差连接(LAuReL), FFN 层从 2048 维投射到 16384 维(GeGLU激活), 比例异常宽, 可能部分参数可选择性开关以实现 Matformer. 每层嵌入被用于 FFN 后的操作, 作为低秩投影的门控. 这样推理阶段, 就可以根据当前的请求量确认模型需要激活多少参数, 这种设计实现了 "一次部署, 多档可用" 的灵活部署方案. 参见 [知乎--北方的郎--揭秘Gemma3n背后的引擎: MatFormer弹性架构深度解析](https://zhuanlan.zhihu.com/p/1930197318738633011) |
|  3  | [Chain-of-Model Learning for Language Model](https://arxiv.org/abs/2505.11820) | NA | 把权重分成了 N 个 Chain, 每一个位置的值只激活当前与其前面的 Chain 的值, 在 MHA 阶段, 则是把 Chain 的大小和 head 的大小统一, 这样就能直接复用 Multi Query Attention 的思路. |

## 2.3 模型压缩和量化
-------


[一文弄懂模型知识蒸馏、剪枝、压缩、量化](https://blog.csdn.net/RuanJian_GC/article/details/128841124)

[A Visual Guide to Quantization](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-quantization)

[PrismML 于 2026/11/24 开源 Ternary Bonsai 2.5 27B](), 把阿里 Qwen3.8-27B 的 27.36B 参数三值量化到 5.93GB, 约为 FP16(半精度浮点)权重 53.8GB 的九分之一, 可在纯 CPU、笔记本和单张消费级显卡上通过 llama.cpp 本地运行. 官方模型卡数据显示, 压缩版五项工具调用基准平均 77.2 分, FP16 版本为 77.7 分.

[巴黎·萨克雷大学的科研团队公开了将权重限制为“−1、0、＋1”三种类型的LLM“Triolet”. ](https://huggingface.co/Zual/Triolet-1.7B), 精度: GSM8K: 90.1%
MATH-500: 83.6%, 9种基准测试平均: 67.3%, 模型容量: 355MB. 基准测试平均值比原模型的78.0%有所下降, 但权重的容量缩小到约原来的1/10.

| 技术 | 描述 |
|:---:|:---:|
| 量化 | 类似 "量子级别的减肥", 神经网络模型的参数一般都用 float32 的数据表示, 但如果我们将 float32 的数据计算精度变成 int8 的计算精度. 则可以牺牲一点模型精度来换取更快的计算速度. |
| 蒸馏 | 类似 "老师教学生", 使用一个效果好的大模型指导一个小模型训练, 因为大模型可以提供更多的软分类信息量, 所以会训练出一个效果接近大模型的小模型. [详解 4 种模型压缩技术、模型蒸馏算法](https://zhuanlan.zhihu.com/p/638092734) |
| 剪裁 | 类似 "化学结构式的减肥", 将模型结构中对预测结果不重要的网络结构剪裁掉, 使网络结构变得更加 "瘦身". 比如, 在每层网络, 有些神经元节点的权重非常小, 对模型加载信息的影响微乎其微. 如果将这些权重较小的神经元删除, 则既能保证模型精度不受大影响, 又能减小模型大小. 参见 [论文总结 - 模型剪枝](https://xmfbit.github.io/2018/10/03/paper-summary-model-pruning/) |
| 神经网络架构搜索(NAS) | 类似 "化学结构式的重构", 以模型大小和推理速度为约束进行模型结构搜索, 从而获得更高效的网络结构. 参见 [一文详解神经网络结构搜索(NAS)](https://zhuanlan.zhihu.com/p/73785074). |

[LookAtMyQuant](https://github.com/ShinMegamiBoson/lookatmyquant) 这套压法是真狠: Qwen4-35B-A3B 原版 BF16 三项平均 85.28%, 18.6GB 档 85.00%, 连 3.5GB 手机分片都有 83.50%. 不是硬砍, 是按 KL 散度逐块挑编码, 哪块压了最伤就给哪块留精度.


## 2.4 模型可编辑
-------

| 编号 | 日期 | 模型/论文 | 团队 | 详情 |
|:---:|:---:|:---------:|:---:|:----:|
| 1 | 2026/11/02 | [Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights](https://rikiyat.github.io/blog/weight-space-programming) | MIT CSAIL | 提出「权重空间编程」: 不让 LLM 写训练循环、不用梯度下降, 而是让前沿模型 GPT-6 Astra 直接读/写其它网络权重. 实验包括: ①只看原始权重识别出 PPO 训练的小游戏策略网络和扩散模型目标; ②从零写出 MinAtar 游戏网络, 部分表现超过 PPO 训练 1 亿步的基线; ③定位 Qwen3.5-0.8B 中导致推理死循环的晚期 MLP 方向, 仅修改 0.016% 权重(约 13.1 万参数), MATH-500 从 7.9% → 48.1%, GSM8K 13.8% → 67.1%, IFEval 21.0% → 62.3%. 本质不是“凭空教会新能力”, 而是移除阻碍已有能力输出的故障(推理循环). 随后 [simonw](https://x.com/simonw) 发帖称在笔记本电脑上用 Qwen 3.8 27B 试了一下, 发现经过 45 分钟多后, 那个模型也能做到同样的事情. [2026/11/03, Qwen 3.8 27B on my laptop can interpret model weights, too](https://simonwillison.net/2026/Nov/3/qwen-can-interpret-model-weights). [2026/11/03, yishan @tspy, 权重空间编程的火花: 大模型可以原生读取和写入神经网络权重(中文版)](https://x.com/tspy/status/2117419870304538934) |
| 2 | 2026/10/27 | [Logs: LLMs can understand and write neural network weights](https://github.com/RikiyaT/lm_understand-logs) | lm_understand-logs 公开了一组实验的全部过程: 让大模型直接读懂、甚至从零写出神经网络的权重. 它是博文《Sparks of Weight Space Programming》背后八项实验的完整日志. 八个实验个个离谱: 只看权重判断一个网络是拿哪个游戏训出来的、修好一个坏掉的网络、从零写一个 150 万权重的围棋网络、揪出一个爱拍马屁的语言模型、给模型提升数学能力. 用的是 OpenAI 的 gpt-6-astra, 通过 Codex CLI 调用. 很多 AI 研究只给结论, 你没法知道模型到底是怎么做到的. 这份日志把 1125 轮对话全摊开: 发给模型什么、模型回了什么、跑了哪段代码、每个数值怎么评估, 都在里面. Codex 自带的搜索、子代理这些工具全关了, 每一轮都审计过是无工具轮次, 想复核结论可以一轮一轮对着看. |
| 3 | 2026/12/09 | [Seth Burkart @SethBurkart, 我们训练了一个全新的 Transformer, 让它同时从任意一组开源模型中借用权重, 这些模型涵盖不同的架构、规模和分词器. 它的表现优于从头训练, 随着可用模型数量增加而提升, 还能压缩到零推理成本. 🧵](https://x.com/SethBurkart/status/2130560866575847567) |

## 2.5 权重硬化
-------

[2026/11/02, vixhal-baraiya/qwenGPU](https://github.com/vixhal-baraiya/qwenGPU) | [vixha @TheVixhal, 认识 qwenGPU: Qwen3.5-2B, 其权重内部内置一个 SIMT GPU, 在 Qwen 自身的层前面有 45 个编译层, 利用其 Gated DeltaNet 层作为寄存器和内存. ](https://x.com/TheVixhal/status/2116938733815738516)


[2026/11/03, 认识一下 qwenFS: Qwen3.5-2B, 其文件系统直接编译到其权重中](https://x.com/TheVixhal/status/2117641713036759494). 没有任何东西在模型外部运行. 它在 Qwen 自身的 24 层前面添加了 8 层, 使用注意力机制来保存文件, 并使用 Gated DeltaNet 状态来保存表格. 每次保存和读取都在模型自身的正向传播中运行. 写入操作将其文本存储在复制层的注意力日志中, 以文件、版本和偏移量作为键. 读取操作使用相同的键, 因此注意力机制会逐个标记精确地复制回文本.

[2026/11/05, Deepak Singh @deepaksinghml, 认识一下 qwenLab: Qwen3.5-9B, 内部居住着六个小型 transformer. 每个都是一个 420k 参数的模型, 学习模块化加法, 这是经典的 grokking 任务. 该模型在自己的前向传播中并排训练它们, 由 Qwen 决定如何进行. ](https://x.com/deepaksinghml/status/2118047922403324115)

[2026/12/02, Fermion @fermion_ai, 隆重介绍 QwenLinux: 一台完整的 32 位图灵完备 RISC-V 计算机, 直接在 Qwen3.5 的权重内部运行主线 Linux. ](https://x.com/fermion_ai/status/2128150476088823844)[公告](https://fermionresearch.com/research/qwenlinux), [GitHub](https://github.com/fermionresearch/qwenlinux), [重量](https://huggingface.co/FermionResearch/QwenLinux-0.8B), [HF](https://huggingface.co/fermionresearch), [研究](https://fermionresearch.com/research).


## 2.6 Loop Transformer
-------

| 日期 | 概要 | 论文 / 链接 | 团队 | 描述 |
|:---:|:----:|----------:|:----:|:----:|
| NA | NA | [](https://arxiv.org/abs/2611.34923) | NA | Qwen3.5-0.8B 持续预训练数据效率直接拉升1.4倍！字节跳动Seed全新MoLT论文, 把Loop Transformer的实用性又拉高一截！他们重新回答了一个底层问题: 两个Loop之间到底该传什么? ！答案不是传统的Hidden State, 而是把Attention里的KV当成可选择性复用的跨循环记忆(MoLA). 再进一步做成U形结构(U-MoLT), 把记忆构建和预测计算解耦, Prefill阶段可以跳过大量无用的Decoder遍历, 开销明显下降. [](https://github.com/hustvl/MoLT)
| NA | NA | [](https://arxiv.org/abs/2612.11533) | 新加坡国立大学 | [](https://github.com/haiquanlu/LoopMax) | 一种专为循环 Transformer 设计的推测解码技术. 这个思路很有意思. 大语言模型不再使用单独的草稿模型, 而是利用自身早期的计算迭代来预测 token, 再用完整的计算来验证这些预测. 主要结果: 贪心解码平均加速 9.9 倍. 每次验证平均接受 16.3 个 token. 无需单独的草稿模型. 专为循环 Transformer 设计. |



# 3 推理框架
-------


## 3.1 推理框架汇总
-------

[大模型推理框架概述](https://zhuanlan.zhihu.com/p/659792625)

[大模型推理部署: LLM 七种推理服务框架总结](https://blog.csdn.net/m0_59596990/article/details/135311245)

[29 种本地部署大模型和调用的工具平台分类与总结](https://blog.csdn.net/l35633/article/details/138379452)

[phoronix, 2024/12/07, Llamafile 0.8.17 Brings New Web UI For This Easy-To-Distribute AI LLM Framework](https://www.phoronix.com/news/Llamafile-7-Released)


### 3.1.1 推理引擎框架
-------


#### 3.1.1.1 通用引擎
-------

| 编号 | 推理框架 | 团队 | 介绍 |
|:---:|:-------:|:---:|:---:|
|  2 | [Text Generation Inference(TGI)](https://github.com/huggingface/text-generation-inference) | HuggingFace | Text Generation Inference(TGI) 是 HuggingFace 推出的一个项目, 作为支持 HuggingFace Inference API 和 Hugging Chat 上的 LLM 推理的工具, 旨在支持大型语言模型的优化推理.  |
|  3 | [FasterTransformer](https://github.com/NVIDIA/FasterTransformer) | NVIDIA | NVIDIA FasterTransformer (FT) 是一个用于实现基于 Transformer 的神经网络推理的加速引擎. 它包含 Transformer 块的高度优化版本的实现, 其中包含编码器和解码器部分. 使用此模块, 您可以运行编码器 - 解码器架构模型 (如: T5)、仅编码器架构模型 (如: BERT) 和仅解码器架构模型 (如: GPT) 的推理. FT 框架是用 C++/CUDA 编写的, 依赖于高度优化的 cuBLAS、cuBLASLt 和 cuSPARSELt 库, 这使您可以在 GPU 上进行快速的 Transformer 推理.  |
|  4 | [DeepSpeed-Mll](https://github.com/microsoft/DeepSpeed-MII) | MicroSoft | DeepSpeed-MII 是 DeepSpeed 的一个新的开源 Python 库, 旨在使模型不仅低延迟和低成本推理, 而且还易于访问.  |
|  5 | [FlexFlow Server](https://github.com/flexflow/FlexFlow) | Leland Stanford Junior University | 一个开源编译器和分布式系统, 用于低延迟、高性能 LLM 服务.  |
|  6 | [LMDeploy](https://github.com/InternLM/lmdeploy) |  [MMDeploy](https://github.com/open-mmlab/mmdeploy) 和 [MMRazor](https://github.com/open-mmlab/mmrazor) 团队联合开发 | 一个 C++ 和 Python 库, 用于使用 Transformer 模型进行高效推理. |
|  7 | [CTranslate2](https://github.com/OpenNMT/CTranslate2) | OpenNMT | 一个快速推理引擎, 适用于 Transformer 模型, 提供高效的推理能力和性能优化技术. 在本文中, 我们将探索与 CTranslate2 相关的关键功能、模型类型、安装过程、基准测试以及其他资源. |
|  8 | OpenLLM | OpenLLM | 用于在生产中操作大型语言模型 (LLM) 的开放平台. 为核心模型添加 adapter 并使用 HuggingFace Agents, 尤其是不完全依赖 PyTorch |
|  9 | Ray Serve | NA | 一个可扩展的模型服务库, 用于构建在线推理 API. Serve 与框架无关, 因此你可以使用单个工具包来服务深度学习模型中的所有内容. 稳定的 Pipeline 和灵活的部署, 它最适合更成熟的项目 |
| 10 | MLC LLM | NA | MLC LLM 是一种通用部署解决方案. 可在客户端 (边缘计算), 例如 Android 或 iPhone 平台上, 本地部署 LLM. [MLC LLM: 将 LLMs 部署到消费类硬件的优势、挑战以及解决方案](https://blog.csdn.net/FrenzyTechAI/article/details/132340135) |
| 11 | [PaddlePaddle/Anakin](https://github.com/PaddlePaddle/Anakin) | BaiDu | 一个高性能的跨平台推理引擎, 可以在 x86 CPU, ARM, NVIDIA GPU, AMD GPU, 比特大陆以及寒武纪等设备上运行. |
| 12 | [mllm](https://github.com/UbiquitousLearning/mllm) | [UbiquitousLearning](https://ubiquitouslearning.github.io/mllm_website) | 一个快速轻量级的多模态 LLM 推理引擎, 适用于移动和边缘设备, C/C++ 实现, 无任何其他依赖, 并针对多模态比如 fuyu-8B 进行了优化, 支持 ARM NEON 和 x86 AVX2 加速, 以及 4BIT 和 8BIT 整数量化. |
| 13 | [XiaoMi/Mace](https://github.com/XiaoMi/mace) | 小米 | MACE (Mobile AI Compute Engine) 是一个针对移动异构计算平台优化的深度学习推理框架. 它专注于以下目标: 性能、功耗、响应性、内存使用和库体积、模型保护以及平台覆盖. MACE 支持 TensorFlow、Caffe 和 ONNX 等多种模型格式, 并提供了丰富的示例和文档. |
| 14 | [Google-AI-Edge/litert](https://github.com/google-ai-edge/LiteRT) | Google Ai Edge | LiteRT(原名 TensorFlow-Lite) 是 Google 开源的高性能端侧 AI 运行时 |
| 15 | [AliBaBa/MNN](https://github.com/alibaba/MNN) | AliBaBa | MNN 是一个高效轻量级的深度学习框架, 在阿里巴巴的关键业务场景中得到广泛应用. 它支持深度学习模型的推理和训练, 在设备上具有业界领先的性能. MNN 还提供了一系列工具, 包括模型转换、压缩、表达式计算等功能. 参见 [语雀-MNN-中文文档](https://www.yuque.com/mnn/cn). |
| 16 | [Tencent/TNN](https://github.com/Tencent/TNN) | Tencent | TNN 是由腾讯优图实验室和广影实验室开发的一个跨平台、高性能的深度学习推理框架. 它具有跨平台能力、高性能、模型压缩和代码裁剪等多项优秀特性. TNN 在原有的 ncnn 和 Rapidnet 框架基础上, 进一步加强了对移动设备的支持和性能优化, 同时也借鉴了业界主流开源框架的高性能和良好扩展性特点, 扩展了对 X86 和 NV GPU 的支持. TNN 已经被应用于腾讯移动 QQ、微视、Pitu 等多个应用中. |
| 17 | [Paddle-Lite](https://github.com/PaddlePaddle/Paddle-Lite) | [PaddlePaddle](https://www.paddlepaddle.org.cn/lite) | Paddle Lite 面向端侧场景的轻量化推理引擎 Paddle Lite, 可以实现飞桨模型在 x86/ARM 平台下多种 OS 内的高效部署, 同时支持在 10 种以上的 GPU/NPU 异构后端上进行推理加速和混合调度. 是一个高性能、轻量级、灵活性强且易于扩展的深度学习推理框架, 定位于支持包括移动端、嵌入式以及边缘端在内的多种硬件平台. 它提供了简单易用的部署流程, 支持多种硬件平台和多种编程语言, 并且具有优秀的加速、优化策略及实现. |
| 18 | [uTensor]() | NA | NA |
| 19 | Core ML | Apple | NA |
| 20 | MediaPipe | Google | NA |
| 21 | ByteNN | 字节跳动 | [字节跳动ByteNN端智能业务落地背后的技术挑战.pdf](https://max.book118.com/html/2022/0725/5202242220004312.shtm), [QCon 上海 2021](https://time.geekbang.org/course/detail/100822501-811440)
| 22 | [JD/xllm](https://github.com/jd-opensource/xllm) | 京东 | [京东 xllm 功能介绍](https://xllm.readthedocs.io/zh-cn/latest/features/overview), [xLLM Technical Report](https://arxiv.org/html/2510.14686) |
| 24 | [z-lab/dflash](https://github.com/z-lab/dflash) | DFlash 是一种轻量级块扩散模型, 专为投机解码设计. 它能够高效且高质量地进行并行投机. |
| 26 | [](https://github.com/ddalcu/mlx-serve) |
| 27 | [](https://github.com/opensetlabs/openset-llm)
| 28 | [](https://github.com/tjm8874/LeanSonic)
| 29 | [](https://github.com/cglab-public/warpgrid) | 一个面向统一内存工作站和本地加速器的裸机级 LLM 推理引擎: 用 C++20 写一套 host 层, 下面分别接 NVIDIA CUDA 和 Apple Metal 两个原生后端, 目标不是“支持所有模型”, 而是把少数新型 MoE / 投机解码模型在本地大内存机器上跑到接近带宽上限. |
| 30 | [](https://github.com/ninehills/ascend-ovisocr) | Gemini 4 完成的 Ascend OvisOCR3 推理引擎来啦. 相比于 vllm-ascend 0.32.0, 单并发提速 7.61x, 8并发提速 4.56x. |
| 31 | [](https://github.com/turbo-tan/tqllm) | tqLLM 最快的推理引擎, 性能超越 Strata、project-maya、PolyStrata 和 llama.cpp
而且在一款使用了近 10 年的 AMD RX 580 上, 速度达到 llama.cpp 的 1.6 倍. |
| 32 | [](https://github.com/ashhart/TensorFold) | 在 AMD 平台上, 本地推理通常意味着 ROCm 或 HIP. TensorFold 的纯 Vulkan 引擎现已合并: 一个 8.8 MB 的二进制文件, 在 Strix Halo 上以 324 tok/s 的速度解码 0.8B 模型, 而 llama.cpp 为 231 tok/s. [engines/vulkan_tf: standalone AMD Vulkan LLM and VLM engine- #5711](https://github.com/ashhart/TensorFold/pull/5711)
| 33 | [](kindlingai/gr8) | 一个从零开始用 CUDA 编写的推理引擎, 可在一到六个 DGX Spark 盒子上运行,  跳过了 vLLM, 跳过了 PyTorch, 跳过了 NCCL. 它仅暴露一个兼容 OpenAI 的端点. 支持的模型: GLM-5.3、GLM-5.3-Flash、DeepSeek-V4.1-Flash、Qwen3.8-Flash-Next、Inkling-2-Mini、Qwen3-VL-Embedding、Drama 3.
GLM-5.3 在 TP=4 时默认 KV_FORMAT=int4, CAP=513536, 最大模型长度 513522, 可达 8 个并发; 切换到 fp8 时 CAP 降至 485376. GLM-5.3-Flash 在 TP=2 时默认 SESS=4; 在 SESS>=2 时启用 MTP=3 和共享 waterfill, 在单机一个 docker 运行中占 87 GB. 安装: 获取 docker/compose.yaml 和 .env.example, 将其指向你的模型路径, 然后 docker compose up. 对我们来说值得: 它节省了大约每 GPU 小时 2 美元的云账单; 入门门槛是 GB10 硬件和愿意捣鼓的意愿. 结论: 自制的小型引擎先蚕食边缘推理, 然后再回来抢云端的份 |
| [](https://github.com/kvcache-ai/ktransformers) |
| [](https://github.com/trymirai/uzu) |
| [](https://github.com/yasakani-dev/yasakani) |



#### 3.1.1.2 VLLM 系列
-------

| 编号 | 推理框架 | 团队 | 介绍 |
|:---:|:-------:|:---:|:---:|
|  1 | [vLLM](https://github.com/vllm-project/vllm) | UC Berkeley | vLLM 是一个开源的大模型推理加速框架, 通过 PagedAttention 高效地管理 attention 中缓存的张量, 实现了比 HuggingFace Transformers 高 14-24 倍的吞吐量. PagedAttention 是 vLLM 的核心技术, 它解决了 LLM 服务中内存的瓶颈问题. 传统的注意力算法在自回归解码过程中, 需要将所有输入 Token 的注意力键和值张量存储在 GPU 内存中, 以生成下一个 Token. 这些缓存的键和值张量通常被称为 KV 缓存. [vLLM(二) 架构概览](https://zhuanlan.zhihu.com/p/681716326) |
|  2 | [](https://github.com/syv-ai/HyperQwen) |


#### 3.2.1.3 LLAMA.CPP 系列
-------

| 编号 | 推理框架 | 团队 | 介绍 |
|:---:|:-------:|:---:|:---:|
| 23 | [Anbeeld/beellama.cpp](https://github.com/Anbeeld/beellama.cpp) | BeeLlama.cpp(或简称 Bee)是一个以性能为核心的 llama.cpp 分支, 旨在从本地 GGUF 推断中榨取更多速度和上下文. 它保留了熟悉的 llama.cpp 工具和服务器流程, 同时增加了 DFlash 投机解码、自适应草稿控制、TurboQuant/TCQ KV 缓存压缩和推理环保护, 并支持完整的多模态. |
| 24 | [](https://github.com/JakeATX/llamAmpere) |
| 24 | [kabedayo/llama.cpp-memt](https://github.com/kabedayo/llama.cpp-memt) | [2026/11/29, LORE @LOREbeginning, 给 Qwen3.8 27B 加上了 MemT(让大语言模型保存记忆的机制)！！](https://x.com/LOREbeginning/status/2127019981439225925), [MemT fork — llama.cpp with persistent memory](https://github.com/kabedayo/llama.cpp-memt), [kabe0515/memt-Qwen3.8-27b-nf4-gguf](https://huggingface.co/kabe0515/memt-Qwen3.8-27b-nf4-gguf)
| 25 | [](https://github.com/karpathy/llama2.c) |
| 26 | [](https://github.com/AtomicBot-ai/atomic-llama-cpp-turboquant) | 推理速度也被拉开了. RTX 4060 Ti 8GB 上, Atomic Chat 把高频专家层钉在显存里, 标称 74.2 tok/s, 对比 Strata 的 41.1 和 llama.cpp 的 28.1 优势明显. |
| 27 | []() | tela 是 Sfumato AI 做的 零 Python、单二进制 C++20/CUDA 推理引擎, 专门跑 MiniMax-H3 这一族模型(Ref2VA、FL2VA、MiniMax-H3-Image、pi-H3、Viggle Remake), 定位是替代「ComfyUI + Python 节点图」这套本地生成栈, 面向 CLI、HTTP 服务和 Agent 调用. README 第一句就是立场: "Agents do not connect nodes with wires. They run code". 它解决什么问题. ComfyUI 的节点图是给人拖线用的, 对程序不友好: 没有稳定 CLI、没有可预期的接口、每次冷启动要加载整套 Python 运行时. tela 把整条链路编译成一个可执行文件, 提供可预测的 CLI flag、一个常驻 HTTP 服务(OpenAI 兼容 /v1/*)以及 agent skill, 模型留在显存里, 脚本或 AI Agent 直接调. |
| [](https://github.com/haschka/qe) | 一个用 C 语言编写的全新 AI 引擎, 在同一台 CPU 上的速度比 llama.cpp 快了 2 倍多！不用 GPU, 不用 CUDA, 也不用 ROCm. 同样的模型、同样的电脑, 生成 token 的时间缩短了一半.  |


#### 3.1.1.1 裸机引擎
-------

[2026/11/28, Konark Modi @konarkmodi, 我把一个大语言模型放进了浏览器标签页. 没有服务器, 没有 GPU, 没有 API 密钥, 在 CPU 上就能运行. ](https://x.com/konarkmodi/status/2126462416426815848) 受 [llm.asm](https://github.com/alesha-pro/llm.asm) 和 [unkernel](https://unkernel.dev) 启发, 里面有什么: • Qwen3-1.7B 和 0.6B, Unsloth 的 4 位权重; • 用 Zig 编写的引擎, 最初是从 llm.asm(纯 x86 汇编)移植而来; • 支持多线程的 WASM, 带有 SIMD; • 输入 /python, 模型会编写在沙盒中运行的代码, 也能在你的标签页中运行. 注意事项: 首次加载需要下载 382 MiB 或 1 GB(之后会缓存), 较大的模型需要约 1.3 GB 内存, 小模型可能会自信地给出错误的事实. 桌面端效果最佳.

[unkernel 让我重新爱上了网页平台. 使用 WebGPU 运行小型、有用的 LLM. 像 fx 一样的编码工具, 搭配 Wasm. 现在还能启动一个完整的 Linux 环境作为沙盒.
这是一个在浏览器中运行的完整代理环境！](https://lo0.web.app]



| 编号 | 推理框架 | 团队 | 介绍 |
|:---:|:-------:|:---:|:---:|
| 1 | [](https://github.com/alesha-pro/llm.asm) | [2026/11/27, Swarogan @swarogan, 在一个仅有 24 KB 的操作系统上, 速度比 llama.cpp 快 32%！一位程序员打造了一个仅有 24 KB 的操作系统, 完全使用 x86-64 汇编语言编写, 可直接在硬件上运行 Qwen3-0.6B 模型. ](https://x.com/swarogan/status/2126228659560177910). |
| 2 | [](https://github.com/yunwei37/modelos) | 裸金属操作系统, 用于推理/训练, 并支持 GPU: 在冷启动、多模型、短请求和小模型场景下, 速度可以快得多(仍在优化中). 没有 CUDA, 没有 Linux, 没有进程、文件系统和用户空间 |
| 3 | [](https://github.com/dcherrera/bootai) | [2026/11/30, David Herrera @TeamIDElab, 我在二月份做了一个: BootAI, 一个纯 C 的 LLM 引擎, 直接在硬件上启动, 完全不使用操作系统. 通过 OpenAI API 直接连接到网络 MDN](https://x.com/TeamIDElab/status/2127193112392994990)


### 3.1.2 推理加速库
-------


| 编号 | 加速框架 | 团队 | 介绍 |
|:---:|:-------:|:---:|:---:|
| 1 | [ARM-software/CMSIS-NN](https://github.com/ARM-software/CMSIS-NN) | ARM | CMSIS-NN 是一个高性能的神经网络内核软件库, 旨在最大化 Arm Cortex-M 处理器上神经网络的性能并最小化内存占用. 它遵循 TensorFlow Lite for Microcontrollers 的 INT8 和 INT16 量化规范, 与 TensorFlow Lite 参考内核完全一致. 该库提供了针对不同 Arm 处理器架构的优化实现, 包括纯 C、 DSP 扩展和 MVE 扩展等. |
| 2 | [SNPE](https://www.qualcomm.com/developer?redirect=qdn) | Qualcomm Snapdragon | SNPE 是 Qualcomm Snapdragon Neural Processing Engine 的简称. SNPE 是神经网络在骁龙平台上推理的开发套件, 方便开发者在使用高通芯片的设备上加速 AI 应用. 支持的模型框架: TensorFlow, CAFFE, ONNX, TensorFlowLite. 比如 [SNPE_Tutorial](https://github.com/gesanqiu/SNPE_Tutorial) |
| 3 | [PX4/eigen](https://github.com/PX4/eigen) | PX4 | Eigen 是一个 C++ 模板库, 用于线性代数: 矩阵、向量、数值求解器和相关算法. 它提供了一个高效、灵活和易于使用的接口, 适用于各种应用程序.|
| 4 | [Google/XNNPACK](https://github.com/google/XNNPACK) | Google | XNNPACK 是一个针对 ARM、x86、WebAssembly 和 RISC-V 平台的高度优化的神经网络推理解决方案. 它不是直接面向深度学习从业者和研究人员使用的, 而是为诸如 TensorFlow Lite、TensorFlow.js、PyTorch、ONNX Runtime 和 MediaPipe 等高级机器学习框架提供低级性能原语, 以加速它们的推理性能. |
| 5 | [OpenBLAS](https://github.com/OpenMathLib/OpenBLAS) | OpenBLAS | 开源的 CPU 线性代数库, 支持多线程和 SIMD 加速, 广泛应用于科学计算和深度学习框架(如 PyTorch). |
| 6 | [Intel MKL(Math Kernel Library)]() | NA | 针对 Intel CPU 优化的数学计算库, 支持矩阵运算、FFT 等. 在 Intel 平台上性能优于 Eigen. |
| 7 | [Arm Compute Library](https://github.com/ARM-software/ComputeLibrary) | ARM | Arm CPU/GPU 的加速库, 支持图像处理和机器学习算子. 针对 Cortex-A/Cortex-M 优化, 兼容 CMSIS-NN46. |
| 8 | [CuPy](https://github.com/cupy/cupy) | NA | 基于 NVIDIA GPU 的数值计算库, 语法兼容 NumPy. 替代部分 Eigen 功能, 适合 GPU 加速场景. |
| 9 | [neon](https://github.com/NervanaSystems/neon) | Intel | neon 是英特尔公司开源的深度学习框架, 致力于在各种硬件上提供最佳性能. 它设计简单易用, 并且具有可扩展性. |
| 10 | [lapack](https://github.com/Reference-LAPACK/lapack) | NA | LAPACK 是一个用于解决常见数值线性代数问题的 Fortran 子程序库. 它是一个免费提供的软件包, 可以包含在商业软件包中. LAPACK 包含了 Fortran 源代码、测试程序、基本线性代数子程序 (BLAS) 的 Fortran 参考实现, 以及 CBLAS 和 LAPACKE 的 C 接口. |
| 11 | [Tencent/ncnn](https://github.com/Tencent/ncnn) | Tencent | ncnn 是一个为手机端极致优化的高性能神经网络前向计算框架. 它从设计之初就深入考虑了手机端的部署和使用. ncnn 无第三方依赖、跨平台, 在手机端 CPU 上的速度快于目前所有已知的开源框架. 开发者可以轻松将深度学习算法移植到手机端高效执行, 开发出人工智能 APP, 将 AI 带到用户的指尖. ncnn 目前已在腾讯多款应用中使用, 如 QQ、Qzone、微信、天天 P 图等. |

## 3.2 推理加速
-------


[知乎 --LLM 推理加速技术简介](https://zhuanlan.zhihu.com/p/691360124)

[bilibili-- 如何将大模型与小模型结合? 这 8 种常用策略必看！附 17 篇案例论文和代码](https://www.bilibili.com/opus/887920175625535524)

[知乎 -- 刀刀宁聊大模型推理 -- 笔记: 学习推理加速半年之总结与迷思](https://zhuanlan.zhihu.com/p/704938096)

[知乎 - 锦年 - 全面解析 LLM 推理优化: 技术、应用与挑战](https://zhuanlan.zhihu.com/p/18736565021)

### 3.2.1 KV Cache 压缩
-------

[SnapKV: LLM 在生成内容之前就知道您在寻找什么](https://blog.csdn.net/qq_36931982/article/details/139118015)

[MiniCache 和 PyramidInfer 等 6 种优化 LLM KV Cache 的最新工作](https://www.51cto.com/aigc/913.html)

[PyramidKV 学习资料汇总 - 动态 KV 缓存压缩技术](https://blog.csdn.net/m0_56734068/article/details/142382328)

[大模型推理加速: KV Cache Sparsity(稀疏化)方法](https://zhuanlan.zhihu.com/p/701580870)

[聊聊大模型推理中的 KVCache 之异构缓存](https://zhuanlan.zhihu.com/p/714288577)

[聊聊大模型推理中的 KVCache 压缩](https://zhuanlan.zhihu.com/p/708946312)


### 3.2.2 低内存推理加速
-------

#### 3.2.2.1 训推一体
-------

[论文笔记: DejaVu、LLM in Flash、PowerInfer](https://zhuanlan.zhihu.com/p/675585887)

[2026/11/04, FHILY👑 @Oluwaphilemon1, Bonsai 2 将 Qwen3.8-27B 据报道已从 55.6GB 压缩至仅 5.9GB, 同时保留了 98.2% 的综合基准性能. ]()

| 编号 | 时间 | 论文 | 描述 |
|:---:|:----:|:---:|:----:|
|  1  | 2025/07/17 | [Apple Intelligence Foundation Language Models: Tech Report 2025](https://arxiv.org/abs/2507.13575v3) | 本文系统介绍了支撑 Apple Intelligence 的两代基础语言模型——3B 参数端侧模型(KV-cache 共享 + 2-bit QAT)与基于 Parallel-Track Mixture-of-Experts (PT-MoE) 的服务器模型(track 并行 + ASTC 硬件压缩), 通过架构、训练、推理三层的协同优化, 在公开基准与人类评估上达到与同规模开源基线相当或更优的水平, 同时显著降低内存、延迟与计算成本. |
|  2  | 2026/04/20 | [Efficient Mixture-of-Experts LLM Inference with Apple Silicon NPUs](https://arxiv.org/abs/2604.18788) | NPUMoE 是一个为 Apple Silicon NPU 设计的 MoE 推理引擎: 通过离线校准 + 静态容量分层 + 分组专家执行 + 负载感知图驻留三件套, 把 MoE 的稠密计算卸载到 NPU、把动态计算留给 CPU, 在 M2 Ultra 上把长上下文 prefill 延迟降 1.32x-5.55x、能效升 1.81x-7.37x、CPU 周期降 1.78x-5.54x, 精度损失 <1.1%. |

| 日期 | 概要 | 论文 / 链接 | 团队 | 描述 |
|:---:|:----:|----------:|:----:|:----:|
| 2025/03 | 通过灵活的内存管理和异步预加载技术提升设备端推理性能 | [FlexInfer: Breaking Memory Constraint via Flexible and Efficient Offloading for On-Device LLM Inference, EuroMLSys '25](https://arxiv.org/abs/2503.03777) | NA | FlexInfer 通过灵活的内存管理和异步预加载技术提升设备端推理性能. 其核心优化策略包括异步预取、平衡内存锁定和灵活的张量保存机制, 能在限定资源下显著提升吞吐率. 核心优化技术:<br>1. 异步预取: 通过提前加载模型参数和中间数据, 减少推理过程中的 I/O 延迟.<br>2. 平衡内存锁定: 动态调整内存分配策略, 避免单一任务占用过多内存导致性能瓶颈.<br>3. 灵活的张量保存机制: 根据计算需求动态调整张量存储方式, 平衡计算效率与内存占用.<br>性能表现: FlexInfer 在端侧推理任务中, 相比传统方法可提升 2~4 倍的吞吐率, 适用于分类、语义分割等场景. |


#### 3.2.2.2 低内存推理
-------

[2026/12/10, yahaa @zihua0, 一文告诉你: Strata、llama.cpp、Colibri, 谁才是单机最强推理引擎](https://x.com/zihua0/status/2130709362931106207)

[2026/12/10, 微信公众号-Agenfly起飞飞, 实测数据告诉你 Strata、llama.cpp、Colibri, 谁才是单机最强推理引擎！](https://mp.weixin.qq.com/s/36bHj0L92bsC1LY4MgLWNQ)

##### 3.2.2.2.1 显存卸载到 DRAM
-------



| 编号 | 时间 | 论文 | 描述 |
|:---:|:----:|:---:|:----:|
|  1  | 2024/09/09 | [Hermes: Memory-Efficient Pipeline Inference for Large Models on Edge Devices](https://arxiv.org/abs/2409.04249) |  多 Loading Agent 并行加载 + Daemon Agent 动态销毁已推理层, 在纯 CPU 边缘设备上同时缓解大模型推理的内存压力和 pipeline stall. 通过 Profiler + Planner + Execution Engine 协作, 将模型加载与推理进行流水线并行, Profiler 先把模型每一层都"摸一遍底",记录它的加载时间、推理时间、内存大小; Planner 拿着这份"层简历"在不同内存约束下挑出最优 LA 数; Execution Engine 才真正下场干活, 根据当前内存约束调度 LA + IA + DA + 信号机制. 这是一种典型的"先量体裁衣、再下场干活"的工程哲学. 实测对 BERT/ViT 最高 4.24× 加速、86.7% 内存下降,GPT 风格模型最高 2.58× 加速、90.3% 内存下降. |
|  2  | 2024/12/04 | [FlexNN: Efficient and Adaptive DNN Inference on Memory-Constrained Edge Devices](https://dl.acm.org/doi/10.1145/3636534.3649391) | FlexNN 针对边缘设备 DNN 推理的"内存瓶颈"问题, 提出 **slicing-loading-computing 联合规划**框架: 离线阶段用 bottleneck-aware layer slicing(按层瓶颈类型选 weights slicing 或 input slicing)切小瓶颈层, 用 preload-aware memory planning(2DBP 半固定时间变体)生成无碎片+零 I/O 等待的内存布局; 在线阶段用 dependency-based synchronization + type-based static allocator 把规划落地为多线程并发执行. 基于 NCNN 实现的 prototype 在 Pixel 6 Pro 上把 ResNet-152 峰值内存砍掉 93.81% 仅增 3.64% 延迟, 支持约 1 秒内动态适配内存预算变化, 是首个把"内存"作为第一优先级设计的移动推理框架.  对应专利 [面向内存受限设备的深度学习模型自适应推理方法及系统(CN118349492A, 202410279838.2)](https://patents.google.com/patent/CN118349492A) |
|  4  | 2026/04/09 | [DuoServe-MoE: Dual-Phase Expert Prefetch and Caching for LLM Inference QoS Assurance](https://arxiv.org/abs/2509.07379)| DuoServe-MoE 是面向资源受限单 GPU MoE 大模型服务的双阶段专家调度系统. 采用双阶段调度核心思想——承认 prefill 与 decode 是"两种生意", 差异化调度. 系统的核心张力在于: prefill 不需要预测器(多 token 几乎激活所有专家), 却必须严格控制峰值内存; decode 只需 Top-k 个专家, 却必须把传输延迟彻底藏到计算背后.整体流程分三步: 离线 preprocess → prefill 调度 → decode 调度. 系统由离线预处理与在线服务两部分组成: ① 离线部分收集专家激活路径、统计 popularity 与 affinity、训练一个轻量 MLP 预测器; ② 在线部分则在 prefill 与 decode 两个阶段采用不同的专家调度策略——prefill 用双 CUDA 流在算非 MoE 层的同时流水化预取专家, decode 用三 CUDA 流把"预测下一层专家"与"传输权重"、"执行计算"三者并行起来.<br>① prefill 阶段所有专家激活密集, 不需要预测, 以双 CUDA 流水线, 把搬运藏进计算里, 一条 communication 流专门搬专家权重, 一条 computation 流同时跑非 MoE 层的计算. 进 MoE 层前同步一下确保权重到位, gate 算完后按专家分组 token, 每个专家只取一次权重; ② Decode 用三 CUDA 流并行, comp 流算 Layer N、pred 流预测 Layer N+1、comm 流在 Layer N 第一专家. 以轻量 MLP 预测器预取下一层专家隐藏传输延迟. 最终实现 TTFT 最高 5.34×、E2E 延迟最高 7.55× 提升.  |

##### 3.2.2.2.2 DRAM 卸载到 Flash
-------

[180B Parameters, 32GB of RAM: Pushing MoE Inference to the Limit with Transformers](https://huggingface.co/blog/moe-expert-streaming) Hugging Face 的一位工程师在 32GB Mac 上运行了 Qwen3.8-Flash-Next, 一个参数为 180B 的 MoE 模型, 由 SSD 上的流媒体专家开发. 它的解码速度大约是每秒 14 个令牌, 比 Strata 引擎慢了大约 6%. 我的看法是: 批量作业没问题, 把实时编码代理放在 GPU 上.

[2026/12/03, LMSYS Org @lmsysorg, 🚀 我们在一块 16 GB 显存的 GPU 上运行了 DeepSeek-V4-Flash(167 GB). 而且真的能跑起来！！介绍一下 Paged Experts. MoE 模型每次只使用少数几个专家. 为什么不把正在使用的专家放在 GPU 上, 其余的留在内存和 SSD 里呢? ](https://x.com/lmsysorg/status/2128232226332745953), [2026/12/02, Paged Experts: Serving MoE Models Larger Than Your GPU in SGLang](https://www.lmsys.org/blog/2026-12-02-paged-experts), [2026/12/03, 铁锤人 @lxfater, 16GB 显存消费卡, 连 167GB 的 DeepSeek-V4-Flash 都能直接跑了！！](https://x.com/lxfater/status/2128391126742683860)

[2026/12/03, Strata, Basalt, PolyStrata and Maya: Which Local Inference Engine Should You Pick?](https://chats-llm.com/en/blog/strata-vs-basalt-qwen38-32gb-vram) [2026/12/04, Damien @cobrax91310, Strata、Basalt、PolyStrata、Maya: 四个本地推理引擎, 一个代码库, 四种不同的押注. ](https://x.com/cobrax91310/status/2128819242002706695) Strata 是主干: 支持的硬件最广, 5 个模型, 也是唯一带有桌面应用的(Tauri 2, 内置 harness). Basalt: 仅支持 Blackwell, 9 个模型, 自带基准测试和探测工具. PolyStrata: 一个安装包包含 13 个模型. Maya: 最大的开放权重模型, 从 8 GB 起.

[2026/12/04, Alessio Serra @alessio__serra, 现在连 SSD 页大小都在影响模型架构了. ](https://x.com/alessio__serra/status/2128815542282674250) minimax m4 的稀疏注意力会选择由 16 个连续 token 组成的块, 使用维度为 256 的共享 KV 头(以保留较大的反向传播分块), 并以 FP8 格式存储. 这样, 每个块恰好能装进一个 4 KiB 的 SSD 页. 我还记得 flash attention 刚发布时, 我第一次意识到 IO 感知的重要性. 几年后, 我们正转向全面感知内存层次结构, 从张量核心分块到 SSD 页.

[llama.cpp 现已支持将 MoE 模型中的专家从磁盘流式加载到 GPU](https://llama.app/docs/moe-cache)


| 编号 | 时间 | 论文 | 描述 |
|:---:|:----:|:---:|:----:|
|  3  | 2025/09/23 | [Scaling Up On-Device LLMs via Active-Weight Swapping Between DRAM and Flash](https://arxiv.org/abs/2504.08378) | ActiveFlow 是首个支持现代非 ReLU 大模型在移动端实现自适应 DRAM 使用的推理框架, 通过跨层激活权重预加载、稀疏感知自蒸馏、DRAM-Flash 交换 Pipeline 三项技术, 在中端 Pixel 6 上首次部署 Mixtral-8x7B 4bit 模型(1.8 tokens/s @ 2.9GB), 相对原始 24.6GB 内存需求压缩 8.5×. |
|  5  | [TurboFieldfare](https://github.com/drumih/turbo-fieldfare) | 开发者 Andrey Mikhaylov 推出的开源 macOS 专属 MoE 模型推理运行时, 7 月 29 日登顶 Hacker News 榜首. 利用 MoE 稀疏激活的天然特性, 搭配分层 LFU 缓存、Metal 异步 IO、SSD 专家权重流式加载, 仅用 2GB 常驻内存在任意 Apple Silicon Mac 本地跑通 Google Gemma 4 26B-A4B, 是端侧 MoE 推理的里程碑式工程实现; 关键技术: 通过 4-8 Bit 混合量化(权重压缩到 14.3GB), 非 Expert 权重(大概 1.68G)和共享 Expert 常驻, 然后通过共享内存池结合 SSD 实现激活权重动态换入换出. |
|  6  | 2026/06/05 | [NeurIPS'25, FlashMoE: Fast Distributed MoE in a Single Kernel](https://arxiv.org/abs/2506.04667) | [osayamenja/FlashMoE](https://github.com/osayamenja/FlashMoE) |
|  7  | [Flash-MoE: Streaming a 397B Parameter Mixture-of-Experts Model from NVMe at 5.7 Tokens/Second on Consumer Hardware](https://github.com/danveloper/flash-moe/blob/main/paper/flash_moe.pdf) | [Hacker News, Flash-MoE: Running a 397B Parameter Model on a Laptop](https://news.ycombinator.com/item?id=47476422), 源代码仓库 [flash-algo/flash-moe](https://github.com/flash-algo/flash-moe). 其外还有其他大佬  FORK 后优化的仓库 [anemll/flash-moe](https://github.com/anemll/flash-moe) 实现了 2-4 BIT 量化. [Anemll/anemll-flash-llama.cpp](https://github.com/Anemll/anemll-flash-llama.cpp) 是基于 Llama.cpp 实现的一套. [Anemll/Flash-iOS](https://github.com/Anemll/Flash-iOS), [Anemll/ds4-ssd](https://github.com/Anemll/ds4-ssd). [2026/03/19, @danveloper, Autoresearching Apple's "LLM in a Flash" to run Qwen 397B locally](https://x.com/danveloper/article/2034353876753592372) |
|  8  | [LLM in a flash: Efficient Large Language Model Inference with Limited Memory](https://arxiv.org/abs/2312.11514) | 本文放弃"把整个 LLM 装进内存"的传统假设, 改为让模型权重常驻闪存、推理时按需增量加载, 并基于闪存硬件特性提出"低秩预测器 + 滑动窗口 + 行列捆绑"三件套, 在仅有一半 DRAM 的条件下端到端推理加速最高达 CPU 4-5×、GPU 20-25×, 从而可运行比内存大 2 倍的模型. 其中① 低秩预测器: 不知道哪些神经元醒, 只搬预测会醒的, 数据搬运从 13.4GB 降到 0.9GB. ② 滑动窗口: 相邻词重复搬, 保留最近 k 个词, 只搬增量  0.9GB 再降到 0.2GB. ③ 行-列捆绑: 零散读取慢, 把列+行读成一个大块, 吞吐从 1.25 提到 2.25 GB/s. 三招合起来, OPT 6.7B 的单 token I/O 延迟从 2196ms 一路压到 87ms. [苹果极致 LLM 端侧方案: LLM in a flash](https://zhuanlan.zhihu.com/p/673775476), [matt-k-wong/mlx-flash](https://github.com/matt-k-wong/mlx-flash) |
|  9  | [JustVugg/colibri, Run 744B to 2.8T parameters](https://github.com/JustVugg/colibri)
| 11  | [MiniCPM-V 4.7]() | [](https://www.qbitai.com/2026/10/503109.html) |
| 12  | [FlashMoE: Reducing SSD I/O Bottlenecks via ML-Based Cache Replacement for Mixture-of-Experts Inference on Edge Devices](https://arxiv.org/abs/2601.17063) |
| 13  | [betelgeuse-ai/betelgeuse](https://github.com/betelgeuse-ai/betelgeuse) | 玩本地大模型的人都知道稀疏混合专家模型(MoE)有一个极度拧巴的硬件悖论: 在逐词生成的解码(Decode)阶段, 因为每个 Token 只激活极少数专家, 哪怕权重放在系统内存里也能跑得挺快; 但一旦在开头喂入几千字的长提示词进入 预填充(Prefill)阶段, 由于上下文中几乎所有专家(Experts)都会被同时唤醒, 显存装不下的权重必须跨 PCIe 总线反复搬运, 首字等待时间瞬间慢如幻灯片. [2026/11/18, lifcc @mylifcc, 这周在 r/LocalLLaMA 引发高度关注的开源推理引擎 Betelgeuse](https://x.com/mylifcc/status/2122963519448461685), 宣布正式攻克了这个困扰小显存玩家一年的 Out-of-Core MoE 预填充瓶颈. 作者展示了一套在平民级旧硬件上的实测数据: 仅用一张 RTX 3060 12GB 显卡 配合 16GB 普通系统内存, 去跑体积远超显存容量的 DeepSeek V4.1 Flash Q8_XL(1017) 高精度模型. Betelgeuse 没有沿用传统按 Token 顺序触发专家加载的笨办法, 而是通过按层批次重排专家调度与异步 DMA 流水线: 在每一层内部, 先将整批输入 Token 命中的所有专家归并去重, 流式一次性过卡算完后再进入下一层, 彻底消除了跨 PCIe 总线的重复权重抖动. 最终在这张百元级 12GB 老卡上, 硬生生跑出了 62 tok/s 的预填充速度与 19 tok/s 的解码速度！[2026/11/29, bebu @bebuu_ai, Betelgeuse v0.8.0 使用一个仅 8.94 MiB 的基于 CPU 的路由模型, 预测接下来需要哪些 MoE 专家. 然后, 在 GPU 忙于运行其他层时, 将这些专家从系统内存加载到显存中. ](https://x.com/bebuu_ai/status/2126982470038134983) |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | 把 GPU、内存和 SSD 一起利用起来. 它不是简单地把模型塞进内存, 而是针对稀疏 MoE 模型, 按需从 SSD、内存加载需要的专家参数. 核心能力: 分层推理: 利用显存、内存和 SSD 运行较大的模型; 自动优化: 根据硬件调整推理配置, 支持 GGUF 模型; Agent 集成: 可连接 Codex、Claude Code、OpenCode 等工具; 项目宣称部分测试场景比 Ollama 快 2 倍以上, 但实际速度仍取决于模型、内存和 SSD 性能. [2026/12/12, Tom Greenwald @tomgreenwald, 编译器即将取代本地 AI 中的定制 GPU 算子](https://x.com/tomgreenwald/status/2131500301316419622) 手写 + 维护海量内核(llama.cpp、MLX 那套),  自动调优器 autotuner(Magnitude 早期那套): 以前是“在你电脑上试几百次找最快方案”, 启动慢、冷门显卡容易崩; 现在是“读芯片规格直接算最快方案”, 不用试、秒启动、崩溃少.  代价小、代码少一半, 新模型新量化当天就能支持.  |
| [](https://github.com/enwove/flyx) | [2026/11/28, ハカセ アイ(Ai-Hakase)🐾生成AI・ComfyUI @ai_hakase_, Enwove 公司开发的「FLYX v0.2.1」是一款完全不依赖Python、CUDA Toolkit、Docker等外部组件、使用C++/CUDA从零开发的开源(Apache-2.0)本地LLM推理引擎！](https://x.com/uctive/status/2123250724649713861)它以约57MB的单个可执行文件形式提供, 适用于Windows, 内置原生cubins, 启动时也不会进行PTX JIT编译, 这是它的一大特点. 最大的亮点在于, 通过将16GB显存的GPU与32GB系统内存结合, 就能在消费级硬件环境中实现高达100万个token的超长上下文处理！在处理超出显存容量的长上下文时, 它会将KV缓存中超出显存的部分转移到系统内存, 并通过采用2位索引的注意力机制进行精确读取.
| [](https://github.com/Dankpaws/DankAttn) | [2026/12/04, bebu @bebuu_ai, Qwen4-35B-A3B 在 32GB 内存的 M5 MacBook Pro 上已经能达到最高 91 tok/s. DankAttn 是一款原生 Metal 4 推理引擎, 它通过直接从 SSD 流式读取模型的 11.9GB PLE n-gram 表来装下模型, 只需在内存中保留 128MB 的缓存. ](https://x.com/bebuu_ai/status/2128789544984322503). 无需通过各种手段绕过统一内存容量限制. 对于本地 AI 来说, 把嵌入表放在 SSD 上, 而不是全部放在统一内存中, 是非常合理的做法.
| [](https://github.com/Helldez/BigMoeOnEdge) | 运行比设备内存更大的混合专家(Mixture-of-Experts)模型. 基于原版 llama.cpp 的 MoE 流式推理引擎, 让手机、笔记本这类内存不够的设备, 也能跑“比自身 RAM 还大”的混合专家模型——只把当前 token 真正要用到的专家权重留在内存里, 其余从闪存按需读取, 且宣称输出与全量加载逐字节一致. |


[2026/11/19, AI Dev Cat @AIDev25, 在strata中, 将--vram-reserve-mlb(VRAM的预留空间设置)多分配一些, prefill速度大幅提升的原因如下. 速度会因是否能激活Layer-major以及额外的作业空间是否能容纳在VRAM中而变化达数十个百分点. 即使未连接显示器, 也需要大约1~1.5GB(目前正在验证中). ](https://x.com/AIDev25/status/2123377208312131640)

[2026/11/26, rS_ローカルLLM×投資 @rS_alonewolf, Strata 的魅力在于, 用普通家庭的 GPU 和 RAM 就能运行 Qwen3.8-Flash-Next 或 Hy4-Flash 这样的大型 MoE 模型.
安装安装程序并选择模型, 就能马上开始对话. ](https://x.com/rS_alonewolf/status/2125908675890204983) 正值蓬勃发展的时期, 频繁更新, 稳定性很高. 作者汇总了很多 Strata 的 fork

| 编号 | 时间 | 论文 | 描述 |
|:---:|:----:|:---:|:----:|
| 13  | NA | [midagedev/bloomery](https://github.com/midagedev/bloomery) | bloomery 是一个用 Rust 从头实现(包括 CUDA 内核)的 MoE 大模型推理服务, 定位是“可平替 llama-server”的高性能服务器. 它主要解决模型太大、一张显卡装不下的问题: 把混合专家模型里被频繁调用的专家放在 NVIDIA GPU 上, 其余专家放到主机内存, 甚至按需从 NVMe 换入, 从而跑起 DeepSeek、Qwen、GLM 等超大 MoE 模型. 接口兼容 OpenAI / Anthropic 和 llama.cpp 的 GGUF 格式与启动参数, 现有客户端基本不用改就能接入, 还支持流式输出、工具调用和并发请求. 256GB 内存, 单卡3090跑 Qwen3.8-Flash-Next, decode ~83 tok/s. , 3090@250W. |
| 14  | NA | HuggingFace 仓库 [jesdga/Qwen3.8-Flash-Next-Basalt](https://huggingface.co/jesdga/Qwen3.8-Flash-Next-Basalt) 而是 Qwen3.8-Flash-Next(阿里面向 Qwen4 的 MoE 架构预览版, 125B 总参、每 token 激活约 6B, 带视觉和 262K 上下文)的 Basalt 推理专用权重包. 作者 jesdga 把原始权重重打包成 .basalt 单文件格式, 内嵌 tokenizer、MTP 草稿头、视觉投影和量化表, 专门给自研的 Basalt 引擎(Linux + NVIDIA Blackwell 显卡, 如 RTX 5090)用. 它支持 NVFP4、Q8_0、GSQ-RCO、Unsloth 等多种量化, 显存放不下的专家会自动退到系统内存, 并兼容 OpenAI/Anthropic API. 简单说: 这是“让单张消费级 Blackwell 显卡也能跑超大 MoE”的打包推理发行版, 适合本地部署、追求高吞吐和长上下文的用户.
| 15  | NA | [Niko1221/Strata](https://github.com/Niko1221/Strata) | 仅配备 8GB 显存的 GPU 可以超过 20 个令牌每秒运行 Qwen3.8-Flash-Next, 支持最高 128K 上下文. [2026/11/27, 明子206 @mingzi206, 开源社区现在直接把桌子掀了——4GB 破烂显卡、核显轻薄本, 全部当场复活, 直接在本地硬刚 26.4B 参数、支持 100 万长上下文的高智商 MoE 大模型！](https://x.com/mingzi206/status/2126195274704158752)  |
| 16  | NA | [Qwen-V100-llama.cpp](https://github.com/pentaCoxian/Qwen-V100-llama.cpp) | 一套专门拯救老卡的定制版 llama.cpp 分支(Qwen-V100-llama.cpp), 把两张老旧的 V100 32G 压榨到了极致——不靠 NVLink, 就能把 125B 的多模态 MoE 巨兽 pQwen3.8-Flash-Next](https://huggingface.co/pentacoxian-dev/Qwen3.8-Flash-Next-IQ3E-Q8D-MTP-GGUF) 跑出近 190 tok/s 的断层速度！1️⃣ 放弃负收益的张量并行, 改走极致层切: 两张卡不走开销巨大的 Tensor Split, 而是通过 50 多项底层 PCIe 优化与算子融合做精细化 Layer Split, 双卡功耗锁在 200W, 连 CPU 用的是老旧的至强 E5, 照样彻底抹平跨卡通信瓶颈; 2️⃣ MTP 投机采样直接起飞: 针对代码和结构化任务配合专门定制的 64K 多语言草稿词表, 实测表现极其夸张: 3️⃣ 刀尖舔血吃满 262K 与视觉模态: 很多人以为老卡带不动多模态加长文本, 作者把视觉投影层重新量化为 Q8_0(体积从 904MB 砍到 613MB), 配合图像动态缩放, 最终让 CUDA0 显存卡在 32.26G(极限 32.77G), 硬生生把 262K 全量上下文和 4K 图像理解全塞了进去, 宿主机内存甚至只要 32GB. |
| 17  | NA | [Niko1221/Strata](https://github.com/Niko1221/Strata) | [Blueorbit @blue0orbit, 我在我的 Windows 笔记本电脑上比较了 Strata 引擎 0.1.52 和 0.1.59, 该电脑配备 RTX 4090 笔记本 GPU(16 GB 显存)和 80 GB 内存. 最大的提升是在预填充阶段, 即模型开始生成文本前处理提示词所花费的时间. ](https://x.com/blue0orbit/status/2120204537067954585) |
| [QuixiAI/QuixiInfer](https://github.com/QuixiAI/QuixiInfer) | [2026/11/19, Eric Hartford @QuixiAI, 我推出 QuixiInfer —— 我为在单个 GPU 上运行 DeepSeek-v4.1-Flash-1017(256k 上下文)而设计的超级优化推理引擎. ](https://x.com/QuixiAI/status/2123517538697125897)速度约 25-30 tok/s, 在 5090 上可支持多达 3 个并发请求.   从零用 Rust 实现, 灵感来源于 DeepInfer 和 Strata.   使用动态 CPU 和 NVMe 卸载.   |
| [jesdga95/basalt](https://github.com/jesdga95/basalt) | [2026/11/20, Vik | Practical AI & Tech @uctive, 🚀 Basalt v0.5.0 发布了！今天早上, 我们发布了 Strata 与 Basalt 的基准测试. 而且它们已经过时了！😅](https://x.com/uctive/status/2123494900788277688), 此外 fork 版本 [losingle/basalt](https://github.com/losingle/basalt) [2026/11/27, losingle @losingle, 我们在 Omarchy Linux 上, 使用双卡 AMD Radeon AI PRO R9700(gfx1201, 64GB), 将 Inkling-2-Mini(NVFP4-DQ8 + DFlash 2 + Vision)的显存带宽利用率提升至约 95%——基于 Basalt v0.5.7 构建. ](https://x.com/losingle/status/2126250648492810663) |
| [](https://github.com/DevDock-AI/Speedy) | Speedy 是一个修改版的 Strata 引擎, 并从 Qwen3.8 Flash Next 125B MoE 中榨取出了令人印象深刻的性能, 使用了一张较旧的显卡. 125B 参数在 RTX 3080 上运行, 只有 10 GB VRAM. 并且高达 152 个 token 每秒！所有结果都使用了 MTP(推测解码), 这意味着预测多个连续的 token 并一起验证它们. 作者还测试了双 RTX 3080 配置, 在 Q2_0 中达到了 187 tok/s, 在 UD-Q4_K_XL 中达到了 111 tok/s. |
| [SyFI-ServingStudio/SSEngine-GLM5.3-Flash](https://github.com/SyFI-ServingStudio/SSEngine-GLM5.3-Flash) | 🚀 介绍 SSEngine-GLM5.3-Flash: 一个开源预填充引擎, 专为 GLM-5.3-Flash 设计, 支持四张 B200 GPU. 它结合了流水线并行、分层前缀缓存(跨越 GPU 内存、DRAM 和 SSD), 以及最短剩余预填充优先调度器. 📈 在真实硬件上, 它实现了 3.1×(AgentX)和 3.2×(TraceLab)的请求速率, 超越了我们测试过的任何 vLLM 或 SGLang 配置 |
| [mw00/project-maya](https://github.com/mw00/project-maya) | 在你自己的 GPU 上运行 GLM-5.3 (744 B)、GLM-5.3-Flash (321 B)、DeepSeek-V4.1-Flash-1017 (748 B)、MiniMax-M3.1-Flash (428 B)、Hy4-Flash (220 B)、Ling-3.2-air (128 B) 和 Inkling 2 Mini (26 B). [2026/11/27, Alexey Fateev @superalesha, 我的 PR 刚刚在 Project Maya 中落地: 在单个 RTX 3090 上实现 114 tok/s, 针对一个 120.4 GiB 的 MoE 模型, 支持完整的 262K 上下文. ](https://x.com/superalesha/status/2126105865124302914) |
| [StartLuxLabs/StartLux-Prism](https://github.com/StartLuxLabs/StartLux-Prism) | [2026/11/27, 福叔 @fngly343149, 4B 到 27B, int8 与 W4A8 两档量化, 单卡每秒 30.9 条读数. StartLuxLabs/StartLux-Prism 是 StartLux-Decision 模型的专用推理后端, 561 星, 主打精确推理而不是近似. ](https://x.com/fngly343149/status/2126096536128077836)
| [](https://github.com/keinebenutzer/mini_strata) | Strata v0.2.22 是 qwen3.6 的迷你版, 可在 4GB 显存上运行
在 52k 上下文下, 使用 q4_0 量化可达 36 token/s |
| [](https://github.com/hiruhiru2005/sync-strata) |

如下几个仓库 Qwen3.8-35B-A3B

[2026/11/10, Qwen AI Fans @QwenAIFans, 一张 12GB RTX 3060, 把 Qwen3.8-35B-A3B 跑到约 50 tok/s. 整模塞不进显存, 就把 26 层 MoE 卸到内存. 解码约 50, 预填充约 550. 温馨提示: 作者单机自测; 配到 262K, 不等于全程都是 50. ](https://x.com/QwenAIFans/status/2119961674283110774), [empero-ai/Qwen3.8-35B-A3B-Distill](https://huggingface.co/empero-ai/Qwen3.8-35B-A3B-Distill)

[2026/11/27, FHILY👑, @Oluwaphilemon1, 据报道, 一位开发者在本地使用 NVIDIA RTX 3060 运行 Qwen3.8-35B-A3B 时实现了这一成绩, 使用的是 llama.cpp, 并额外占用了 16GB 系统内存. ](https://x.com/Oluwaphilemon1/status/2126159387098058824), 参见 [2026/09/17, Doğukan @DogukanUrker, 在单个 RTX 3060 上运行 Empero 的 Qwen3.8-35B-A3B. 12GB VRAM, 16GB RAM. (配置如下)](https://x.com/DogukanUrker/status/2100346050473074805)

| 编号 | 时间 | 论文 | 描述 |
|:---:|:----:|:---:|:----:|
|  3  | 2026/10/20 | NA | MiniCPM-V 4.7 35B-A3B 通过 LES 前瞻专家调度(Lookahead Expert Scheduling), 协同优化专家加载、计算调度与权重存取, 再结合 DSpark 投机采样适配, 在 iPhone 17 Pro Max 上仅用 3GB 内存实现无损推理与 13+ token/s 的解码速度.  [前瞻专家调度(Lookahead Expert Scheduling)](https://openbmb.cn/model/minicpm-v-4-7) 让 MoE 在端侧运行只是起点, 真正的挑战是同时保留模型能力与流畅的生成速度. 将专家权重存放在 SSD 等存储中可以突破内存容量限制, 但若加载与计算无法有效并行, 频繁的加载等待就会拖慢生成; 限制专家数量、固定专家集合等方式虽能提速, 却可能以模型能力退化为代价.  配套推理引擎 [OpenBMB/llama.cpp-omni配套推理引擎](https://github.com/OpenBMB/llama.cpp-omni) APP [OpenBMB/MiniCPM-V-Apps](https://github.com/OpenBMB/MiniCPM-V-Apps), 权重 [MiniCPM-V-Apps-gguf/MiniCPM-V-4.7-35B-A3B](https://huggingface.co/tc-mb/MiniCPM-V-Apps-gguf/tree/main/MiniCPM-V-4.7-35B-A3B)
| 18  | NA | [davide-troiani/moeshift](https://github.com/davide-troiani/moeshift) | 基于 [OpenBMB/llama.cpp-omni配套推理引擎](https://github.com/OpenBMB/llama.cpp-omni) 继续优化, 在其 LES 以及 MoE-SSD 的基础上进一步优化, 支持 Qwen 3.8 Flash Next 125B(qwen4exp) 和 Qwen3.6-35B-A3B(qwen35moe) 的低内存推理. 一台 24GB Mac上的78GB模型不再是笑话. Qwen 3.8 Flash Next : 14 tok/s 解码, 380 tok/s 预填充, 峰值内存 8.5GB; Qwen3.6-35B-A3B 短上下文 5.4 GB, 长上下文 5.6 GB. |
| 13  | [Edge0-AI/Edge0](https://github.com/Edge0-AI/Edge0) | Edge0 是一个开源流式 MoE 推理框架. 它将经过生产验证的方案——SSD 专家卸载 + Recover-LoRA + prerouter 路由预测——推广为可扩展框架, 在消费级硬件上运行大型稀疏 MoE 模型: 内存峰值由活跃专家集合限定, 而非参数总量. 核心机制: ① SSD 专家卸载: 专家权重按需从存储流式加载; 内存峰值由活跃专家集合限定, 而非参数总量. ② [Prerouter: cross-token routing prediction](https://github.com/Edge0-AI/Edge0/blob/main/docs/prerouter.md): 类似于 MiniCPM-V 4.7 35B-A3B 的 LES. 训练后的预测头提前一步预测专家路由, 使专家加载与前向计算重叠, 而不阻塞计算; 解码吞吐量最高提升 +59%, 收益随存储延迟、模型规模及路由宽度 K 增大. ③Recover-LoRA: 冻结 int4 基座, 通过 FP 教师模型蒸馏训练 LoRA 适配器, 在 4 位下恢复大部分量化损失(见能力评测). 适配器与基座分别存储, 可随时启用或关闭. 两套架构 [edge0-infer](https://github.com/Edge0-AI/Edge0/blob/main/edge0-infer/docs/architecture.md) 和 Edge0-strata. 其中 Edge0-35B 和 Edge0-8B 使用 [edge0-infer 中的原生引擎](https://github.com/Edge0-AI/Edge0/blob/main/docs/legacy-models_zh.md#native-engine-design)(基于 GGML, 提供原生 C++ API), Edge0-145B 与 Edge0-120b 使用 Edge0-strata, 基于 Strata 实现. |
| 14 | [](https://github.com/incoai/splash) | Mac 本地跑大模型, 速度可能比 llama.cpp 快 5 倍. 一个新的开源推理引擎来了. 专门针对 Apple Silicon 优化, GitHub 已超过 2.4K Stars. 它不是简单封装 llama.cpp, 而是结合 DFlash 2 推测解码、专用 Metal 内核和自动内存管理. 推理加速: 项目测试中, 27B 模型解码速度达到 llama.cpp 的 4.5～5.3 倍, M5 Pro 测试中, Qwen3.6-35B-A3B 解码速度达到 210 Token/s. |
| [](https://github.com/opensetlabs/openset-llm) | [2026/11/27, 魏咕咕响 @weiwei2018831, 纯 CPU 的 LLM 推理引擎, 8GB 内存跑 27B 大模型还快 4 倍](https://x.com/weiwei2018831/status/2126142342449250324), openset-llm 是一款开源的纯 CPU LLM 推理引擎: 不用 GPU、只要 8GB 内存, 就能让一台普通机器以 17~20 tokens/s 的速度跑起 27B 参数的大模型, 并对外提供 OpenAI 兼容 API. |
| [LookAtMyQuant](https://github.com/ShinMegamiBoson/lookatmyquant) | [2026/12/10, SuSu_酥酥👅 @NFT_Chen, 🤯彻底干碎了！仅需3.5GB内存本地运行35B的Qwen4-35B-A3B！准确率从87%仅降到85.17%, 真正实现手机级内存跑35B大模型！本地AI彻底被颠覆](https://x.com/NFT_Chen/status/2130772108666093667), 混合量化和Flash split 技术; ① 混合量化, 它的目标不是把整个模型“一刀切”压成 4bit, 而是按每一块权重对输出误差的敏感度, 逐块分配位宽和编码, 在给定体积预算下让精度损失最小;  Flash split 技术, 热专家/稠密层常驻内存, 冷专家进 layer_XX_cold.bin 用 os.pread 从 SSD 按需读, 配 LRU 缓存和双模式路由器. 传统量化工具只管“把文件压小”, 它把内存预算和磁盘预算分开算, 用 I/O 带宽换 RAM 容量. 附带 Apple Silicon(MLX)、NVIDIA CUDA、iOS/macOS Swift 三套运行时. |

| 编号 | 时间 | 论文 | 描述 |
|:---:|:----:|:---:|:----:|
| 10  | [FareedKhan-dev/kimi-k3-in-c](https://github.com/FareedKhan-dev/kimi-k3-in-c) |
| 11  | [](https://github.com/mustafa-sec/kimi-k31-spark) | 为了在一台DGX Spark上运行拥有2.8万亿参数的Kimi K3.1 Pro,
相关的推理引擎改进和量化技术已经公开. 这个模型无法装入128GB的统一内存, 因此在运行时会从SSD中按需读取权重. ■ 优化前后对比 ・模型容量: 1.5TB → 818.8GiB;
・生成速度: 0.59 → 2.35 tok/s; ・SSD读取量: 15.75 → 3.51GB/token; 通过2.58位量化和专家选择处理的优化, 生成速度提升了约4倍. 在31道题的性能评估中, 优化前答对19题, 而4倍速配置下答对了20题.  |


### 3.2.3 首 Token 时延优化
-------

[[Prefill 优化][万字]🔥原理 & 图解 vLLM Automatic Prefix Cache(RadixAttention): 首 Token 时延优化](https://zhuanlan.zhihu.com/p/693556044)

[2026/12/09, 奶 @htGGOtRE3586939, vLLM 发布 v0.35.0: 为什么下一代大模型推理架构, 要把 Prefill 和 Decode 分开?](https://x.com/htGGOtRE3586939/status/2130682539090280451) vLLM v0.35.0 把 P/D 分离(Prefill/Decode Disaggregation)推到更显眼的位置, 核心原因是: 大模型推理的两阶段对硬件的需求本质不同. Prefill 并行处理全部输入 Token, 计算密集、吃 FLOPS; Decode 逐 Token 自回归生成, 低批量下更受显存带宽限制. 传统同实例部署时, 长文档 Prefill 会抢占算力, 拖慢正在进行的 Decode, 造成生成卡顿. 两条解决路线: 一是 Chunked Prefill, 把长输入分块调度、穿插 Decode, 部署简单, 适合单机和中小规模; 二是 P/D 分离, 用独立 Prefill/Decode 实例分别按吞吐和带宽优化、独立扩容, 但代价是 KV Cache 跨设备传输可能成为新瓶颈, 需依赖 NVLink、RDMA 等高速互连. 评价推理服务不能只看 tokens/s, 还要关注 TTFT、TPOT、ITL、P95/P99 和 Goodput. 对单 GPU 开发者, 先掌握单机 Chunked Prefill 更实际; P/D 分离还需解决资源配比、缓存生命周期、故障恢复等工程难题.

### 3.2.4 投机解码
-------


#### 3.2.4.1 投机解码算法分析
-------

[论文导读 | 投机解码加速模型推理](https://zhuanlan.zhihu.com/p/698333087)

[大模型推理妙招—投机采样(Speculative Decoding)](https://zhuanlan.zhihu.com/p/651359908)

[最全 LLM 自投机算法汇总](https://zhuanlan.zhihu.com/p/706111755)

[LLM 推理提速 2.8 倍, CMU 清华姚班校友提出「投机式推理」引擎 SpecInfer, 小模型撬动大模型高效推理](https://www.jiqizhixin.com/articles/2023-05-30-3)

[知乎 - LLM 推理加速新范式！推测解码(Speculative Decoding)最新综述](https://zhuanlan.zhihu.com/p/678404136)

[知乎 - 投机采样(Speculative Decoding), 另一个提高 LLM 推理速度的神器(三)](https://zhuanlan.zhihu.com/p/681401656)

[知乎 - 刀刀宁 - 聊聊大模型推理服务之投机推理](https://zhuanlan.zhihu.com/p/699166575)

[知乎 - hemingkx - 推测解码(Speculative Decoding)哪家强? -- 最新评测基准 Spec-Bench 分享](https://zhuanlan.zhihu.com/p/683995502)

[知乎 - 有没有 speculative decoding 的综述? ](https://www.zhihu.com/question/657854511)

[公众号 - AI闲谈 - 万字综述 10+ 种 LLM 投机采样推理加速方案](https://mp.weixin.qq.com/s/PyAKiFzbQNq6w7HmaTnSEw)

[LLM 推理手册/推测解码](https://dpthinker-ai.github.io/llm-inference-handbook/inference-optimization/speculative-decoding)

| 编号 | 时间 | 文章 | 描述 |
|:---:|:----:|:---:|:----:|
|  1  | 2025/07/04 | [知乎 - Se7en - Speculative Decoding 推测解码方案详解](https://zhuanlan.zhihu.com/p/1920447613800547342) | 本文是 LLM 推理系列的第 4 篇, 介绍 Speculative Decoding 推测解码方案详解, 详细介绍了 EAGLE、Medusa、Lookahead 等主流的 Speculative Decoding 方案. |
|  2  | NA | [从 EAGLE-3 看 Tokenizer 对投机解码的影响](https://zhuanlan.zhihu.com/p/1916965162755285553) | EAGLE3 能带来如此高的加速比, 除了它本身优秀的草稿模型和验证机制外, 是不是还有其他 “玄机”? 不同模型对不同语言的 tokenizer 优化程度不同, 导致它们在多语言场景下的表现差异. Vicuna 的 Tokenizer 在不同语言中普遍呈现出较细的粒度; 从“每步接受多少 Token” 的指标上来看是其他模型的 1.5~2 倍. |
|  3  | 2025/05/24 | [大模型推理 & memory bandwidth bound (4) - Speculative Decoding](https://zhuanlan.zhihu.com/p/1899508608909162422) | 本篇讲解了 Speculative Decoding 的原理, 即以近似模型输出建议 tokens, 目标模型对齐进行并行验证的方式对模型推理进行了加速; 同时, 我们也证明了 Speculative Sampling 的采样方式使得其输出分布与目标模型原有的自回归输出分布保持一致. |
|  4  | 2025/05/05 | [三种投机解码方法对比: Vanilla Speculative Decoding ・ Medusa ・ EAGLE](https://zhuanlan.zhihu.com/p/1902847900742055126) | 作者分析了几个投机算法, 得出总结:<br>1. Vanilla 双模型最易落地, 维护成本在“小模型 + 双 KV Cache”.<br>2. Medusa 把草稿嵌回大模型顶层, 多头 + 树形一次核验, 无需小模型, 但须改写主模型.<br>3. EAGLE 草稿移至特征空间, 接受率最高, 代价是额外 Draft 训练与中间特征. |
|  5  | 2025/07/04 | [知乎 - AI 算法小喵 - 投机解码之 EAGLE: 轻量级草稿模型实现 3-4 倍推理加速](https://zhuanlan.zhihu.com/p/1898466485095098162) | 分享了 Eagle, 一种利用目标模型的 feature, 并在 feature 层面结合 token 信息进行自回归的从而保证生成质量实现加速的草稿模型构建方法, 并在结尾对比了与之非常相似的 MTP. |
|  6  | 2025/06/29 | [大模型推理加速之 Speculative Decoding / 投机解码(上)](https://zhuanlan.zhihu.com/p/1922687688307377206) | 作者阅读了《Fast Inference from Transformers via Speculative Decoding》, 后简单地分析了 speculative decoding 的处理流程以及其中涉及的一些细节 |
|  7  | [知乎 - - 推测解码 - 从 draft model、Medusa、Recurrent Drafter、EAGLE、 Prompt Lookup 到 Lookahead Decoding](https://zhuanlan.zhihu.com/p/19701798414) |  按照 tensorRT-llm 支持的文档 Speculative Sampling 我们把推测解码分成四种类型:<br>1. draft model: 利用更小的 LLM 先快速生成 token 序列, 使用 LLM 进行一次性验证;<br>2. additional heads: 利用在原 LLM 上新增训练的 transformers 的注意力层来生成 tokens;<br>3. Prompt Lookup: 使用 prompt tokens as draft tokens<br>4. Lookahead Decoding: 用历史数据构成 tokens, 但一个批次的构造[ABC,BCD,CDE], 提高单批次推理速度的骚操作. |
|  8  | 2025/05/25 | [知乎 - 笑渐不闻声渐悄 - Speculative Decoding: 总结、分析、展望](https://zhuanlan.zhihu.com/p/1904881828906668879) | Speculative Decoding: 总结、分析、展望 |
|  9  | 2025/01/25 |[知乎 - CarryPls - 大模型推理加速技术调研 - 投机采样](https://zhuanlan.zhihu.com/p/20233143567) | 现有的投机采样架构可以分为 drafter-scorer-sampler 3 层, 该观念来自 vLLM PR:<nbr>1. drafter 生成 draft tokens: 关注 draft tokens 生成速度, 质量和组织形式.<br>2. scorer 利用 target model(大模型)评估生成的 draft tokens 的概率分布. 关注显存使用和验证速度.<br>3. sampler 根据前两步的结果选择接受的 token. 关注 token 接受率. |
|  10 | 2024/09/11 | [知乎 - Sjrrr 大蛇 - 最全 LLM 自投机算法汇总](https://zhuanlan.zhihu.com/p/706111755) | 对业界领先的多个投机算法进行了分析. |
|  11 | 2025/06/08 | [知乎 - 罗西的思考 - 探秘 Transformer 系列之(30)--- 投机解码](https://zhuanlan.zhihu.com/p/1898466485095098162) | 对 BPD 投机论文的详细分析 |



| 编号 | 时间 | 文章 | 描述 |
|:---:|:----:|:---:|:----:|
|  1  | 2025/04/24 | [OPT-Tree: Speculative Decoding with Adaptive Draft Tree Structure](https://arxiv.org/abs/2406.17276) | [Jikai0Wang/OPT-Tree](https://github.com/Jikai0Wang/OPT-Tree), [微信公众号 - 机器学习算法与自然语言处理 - 一步生成超过 10 个 Tokens!! 无损模型解码加速最新工作](https://mp.weixin.qq.com/s?__biz=MzI4MDYzNzg4Mw==&mid=2247563973&idx=2&sn=a4d1f1a7ee39b11af74bdd020cbdd90c&chksm=ea702fbc79a360767cf3bbb1eb4102b1bb22f8e74f5a258cc3cce656cf88f11eb666f3c97917&scene=27) |
|  2  | 2024/06/25 | [Optimizing Speculative Decoding for Serving Large Language Models Using Goodput](https://arxiv.org/abs/2406.14066) | 对于不同系统负载下的所有工作负载, 没有最佳推测长度工作. 根据观察结果, 作者开发了一个动态框架 SmartSpec. SmartSpec 根据一个名为 goodput 的新指标动态确定每个请求的最佳投机长度(从 0, 即无投机到许多代币)——因此相关的投机执行成本, 该指标表征了整个系统的当前观察负载和投机准确性. |
|  3  | 2025/03/07 | [SpecServe: Efficient and SLO-Aware Large Language Model Serving with Adaptive Speculative Decoding](https://arxiv.org/abs/2503.05096) | 在本文提出了 SpecServe, 可根据实时请求负载和系统配置动态调整推测策略. SpecServe 提出了一个理论模型来理解和预测不同场景中推测解码的效率. 此外, 它还实现了智能绘图和验证算法, 以保证最佳性能, 同时实现高 SLO 实现. 在实际 LLM 跟踪上的实验结果表明, SpecServe 始终满足 SLO 并实现了实质性的性能改进, 与最先进的推测推理系统相比, 速度提高了 1.14. |
|  4  | 2024/05/26 | [Kangaroo: Lossless Self-Speculative Decoding via Double Early Exiting](https://arxiv.org/abs/2404.18911) | [华为诺亚 | 提出自推测解码框架: Kangaroo, 降低成本, 提升大模型推理效率！](https://cloud.tencent.com/developer/article/2415194)
|  5  | 2024/10/08 | [](https://github.com/vllm-project/speculators) |
|  6  | 2026/05/16 | [Lever: Speculative LLM Inference on Smartphones](https://arxiv.org/abs/2605.16786) |  本文研究在智能手机上以 DRAM–Flash 混合层级部署十亿参数级 LLM 的解码加速问题. 手机 DRAM 容量(约 10 GB)不足以容纳高质量 LLM 权重, 而容量充足的闪存(约 100 GB)随机读带宽仅约 DRAM 的 1/100. 传统的 flash-backed 自回归解码因此受限于每 token 一次完整权重扫描, 端到端延迟由 I/O 支配(实测 I/O 占比 78.3%–93.3%). 作者的观察是: 投机解码(speculative decoding)的"小模型起草 + 大模型成批验证"结构与手机"DRAM 快而小、Flash 大而慢"的层级恰好同构, 可将逐 token 的搬运摊薄为逐轮次的搬运. 然而现有投机解码方法均基于服务器级加速器假设, 未处理移动端的三个问题: 延长的 I/O 延迟、受限的计算并行度、不规则投机执行. Lever 对投机解码的 drafting / verification / execution 三阶段做联合优化: (i) 以 I/O 与计算感知的增益–代价目标构建 token 树, 树规模由边际收益的停止条件内生决定; (ii) 在目标模型中间层插入轻量预测器, 对低价值枝做带多重保护的早期剪枝; (iii) 在 CPU–NPU 上按阶段与批次特征做异构映射. 在三款手机、四个模型、四个数据集共 48 个配置上, Lever 相对 flash-offloaded 自回归基线几何平均提速 2.93×, 相对链式投机解码提速 1.50×, 相对已有移动端方案 EdgeLLM 提速 1.27×. |

#### 3.2.4.2 MTP/Multi-Token Prediction(多 token 预测)
-------

| 编号 | 时间 | 论文 | 描述 |
|:---:|:----:|:---:|:----:|
|  1  | 2025/07/16 | [Your LLM Knows the Future: Uncovering Its Multi-Token Prediction Potential](https://www.alphaxiv.org/abs/2507.11851) | 实现 MTP 框架, 使预训练的自回归大型语言模型能够执行多 token 预测, 在保持生成质量的同时, 为代码和数学任务提供高达 5.35 倍的推理加速, 以及为一般任务提供约 2.5 倍的推理加速.<br>研究者们评估了自回归模型在语言模型有监督微调阶段对多 token 预测任务的适应能力. 未来值得探索的一个方向, 是在预训练阶段或下游任务自适应阶段引入该方法, 以进一步检验其适用性与效果. 另一个具有前景的研究方向是将基于扩散的生成方法应用于多 token 预测任务. 研究者们认为, 多 token 预测位于完全自回归生成与完全扩散生成之间, 能够在两者之间取得优势的平衡, 兼具效率与质量的潜力. 参见 [机器之心 -- 五倍推理加速, 激发自回归潜能, 苹果新工作让 LLM 预测未来](https://www.jiqizhixin.com/articles/2025-07-24-9) |
|  2  | 2025/06/13 | [Improving Large Language Models with Concept-Aware Fine-Tuning](https://arxiv.org/abs/2506.07833) | 当前主流 LLM 都依赖 next-token prediction 进行训练,, 但它却让 AI 很难真正理解跨越多 token 的完整概念. 于是南洋理工大学最近提出了一项新技术——概念感知微调 (CAFT), 首次实现将 multi-token prediction(多 token 预测) 引入微调阶段, 让模型能够像人类一样理解和学习完整概念. 原来 LLM 只能碎片化理解每个 token, 现在 CAFT 可以为模型添加额外的辅助头, 在主模型学习下一个词的同时, 帮助学习后续 token, 并通过动态调整权重, 确保模型始终优先优化主要任务的损失. 最终 LLM 可以兼顾多 token 概念学习, 形成更为完整的认知, 在推理和生成能力增强的同时, 既不会影响模型本身, 也不会额外增加多余成本. 参见量子位报道 [知乎 - 量子位 - 突破单 token 预测局限！南洋理工首次将多 token 预测引入微调](https://zhuanlan.zhihu.com/p/1931778341473616685), [项目地址](https://github.com/michaelchen-lab/caft-llm). |
|  3  | 2025/09/13 | [FastMTP: Accelerating LLM Inference with Enhanced Multi-Token Prediction](https://github.com/Tencent-BAC/FastMTP/blob/main/FastMTP_technical_report.pdf) | 腾讯开源 LLM 推理加速项目: FastMTP, 主要在推理阶段通过增强多词元预测来改进投机解码, 比传统的逐词生成方式, 在保持输出质量无损的同时, 实现平均2.03倍的加速. 其核心是微调一个共享权重的单 MTP 头, 使其在多个因果草稿步中复用, 从而捕捉更长距离的依赖关系, 提高投机解码的接受率. 同时, 在 MTP 头内引入语言感知的词表压缩, 来进一步降低草稿生成的计算开销.<br>1. 投机解码(Speculative Decoding): 借鉴"草稿+验证"的策略, 由一个快速的草稿模型生成多个候选标记, 用主模型进行批量验证, 实现并行处理, 提高推理效率.<br>2. 共享权重的单 MTP 头: 摒弃传统 MTP 的多独立模块设计, 改用共享权重的 MTP 头递归生成多个标记, 减少内存占用, 迫使模型学习更长距离的依赖关系, 提高草稿质量.<br>3. 自蒸馏训练: 使用主模型生成的数据对 MTP 头进行训练, 通过指数衰减的加权交叉熵损失函数, 让 MTP 头优先学习生成与主模型风格和逻辑一致的草稿, 提高草稿的接受率.<br>4. 语言感知词汇压缩: 在草稿生成阶段, 根据输入语境判断语言, 仅计算高频词汇的 logits, 减少计算量, 验证阶段用全量词汇, 确保输出质量不受影响. 参见 [FastMTP – 腾讯开源的大语言模型推理加速技术](https://ai-bot.cn/fastmtp) 和 [【LLM】大模型投机采样Speculative Sampling推理加速](https://blog.csdn.net/qq_35812205/article/details/149914702) |


#### 3.2.4.2 MoE Spec
-------

| 编号 | 时间 | 论文 | 描述 |
|:----:|:---:|:---:|:----:|
|  3  | 2025/09/13 | [BigMoMo: Efficient Inference of Large-Scale MoE with Speculative Decoding on Mobile Devices](https://arxiv.org/abs/2609.14643) | BigMoMo 提出用投机解码方案, 整体架构分为"生成流"与"系统支撑"两条带. 生成流是: 快速自回归起草 → 专家准入(草稿剪枝 + 专家剪枝)→ 逐层目标 MoE 验证 → 专家搬运(NPU buffer / DRAM LPDDR5X / Flash UFS)→ 专家执行 → 输出聚合与接受反馈. 系统支撑则由 Flash 组织(布局重组、连续性检测、共访问相关性分析)与执行调度(共享 DRAM 缓存专家、地址重映射、DMA/HVX/HMX 双缓冲)构成. 拆开是三件事: 准入决定搬哪些专家——剪掉不会被接受的草稿分支和低价值专家; 组织决定搬得连不连续——按最近三轮的共载入把专家在 Flash 上排成连续块; 调度决定搬运时顺便算什么——用刚好能覆盖等待时长的计算组填住流水线气泡. 在 4 个 MoE 模型 × 5 个 benchmark × 2 个骁龙平台上相对按需自回归卸载平均加速 4.83×, 相对最佳投机感知基线 1.76×, 并将可支持模型规模推进到 80B. |
|  4  | 2026/10/28 | [NeurIPS 2026, Why Speculative Decoding Works Better Than Predicted on Sparse MoE Models](https://arxiv.org/abs/2610.38981) |


### 3.2.5 并行解码
-------

[Accelerating Transformer Inference for Translation via Parallel Decoding](https://arxiv.org/abs/2305.10427)




### 3.2.6 分布式推理
-------


#### 3.2.6.1 分布式推理
-------

| 编号 | 加速框架 | 团队 | 介绍 |
|:---:|:-------:|:---:|:---:|
|  1  | [b4rtaz/distributed-llama](https://github.com/b4rtaz/distributed-llama) | Bart Tadych(b4rtaz) | Distributed Llama 是一个开源项目, 旨在通过张量并行化技术在多台设备上分布式运行大型语言模型 (LLM). 它可以在普通的 CPU 设备上运行 LLM, 通过分布工作负载来提高推理速度, 并将 RAM 使用量分散到多个节点上, 以加速大型语言模型(LLM) 的推理. 该项目支持 Linux、macOS 和 Windows 操作系统, 并针对 ARM 和 x86_64 AVX2 CPU 进行了优化.<br> 主要功能点:<br>1. 支持多个设备组成集群, 利用张量并行和高速以太网同步, 提高推理性能 <br>2. 支持多种 Llama 模型, 包括 Llama 3.1 405B、Llama 3.3 70B 等 <br>3. 提供简单的命令行工具, 可以快速启动根节点和工作节点 <br>4. 支持 API 服务器, 方便集成到其他应用程序中 |
|  2  | [exo-explore/exo](https://github.com/exo-explore/exo) | exo 实验室 | exo 是一个可以在家中使用普通设备运行自己的 AI 集群的项目 <br> 主要功能点:<br>1. 支持多种模型, 包括 LLaMA、Mistral、LlaVA、Qwen 和 Deepseek 等 <br>2. 动态模型分区, 可根据当前网络拓扑和设备资源自动优化模型分布 <br>3. 自动发现设备, 无需手动配置 <br>4. 提供与 ChatGPT 兼容的 API<br>5. 采用对等连接架构, 设备之间地位平等. |
|  3  | [NVIDIA Dynamo](https://developer.nvidia.cn/dynamo) | NVIDIA | NVIDIA Dynamo 是一个开源、低延迟的模块化推理框架, 用于在分布式环境中服务生成式 AI 模型. 它通过智能资源调度和请求路由、优化的内存管理和无缝的数据传输, 实现跨大型 GPU 集群的推理工作负载无缝扩展. NVIDIA Dynamo 支持所有主要的 AI 推理后端, 并提供专门针对大语言模型 (LLM) 的优化, 例如分解服务. [2026/11/27, 𝐲𝐮𝐫𝐨 @yur_o_0, 明白了它的运作原理](https://x.com/yur_o_0/status/2126069019262452125) |
|  4  | [prima.cpp](https://github.com/Lizonghang/prima.cpp) | NA | `prima.cpp` 是 `llama.cpp`(一个性能优异的大模型推理框架)的分布式实现, 它允许您在日常设备上运行 70B 级 LLM--💻 笔记本电脑, 🖥️ 台式机, 📱 手机和平板电脑(GPU 或没有 GPU), 都很好. 参见论文 [PRIMA.CPP: Speeding Up 70B-Scale LLM Inference on Low-Resource Everyday Home Clusters](https://arxiv.org/pdf/2504.08791) |
|  5  | [cake](https://github.com/evilsocket/cake) | evilsocket | 旨在将消费级硬件组合成异构集群, 其中消费级硬件采用多种操作系统, 包括: iOS、Android、macOS、Linux 和 Windows, 从而使 AI 更易于访问. 主要思路是将 transformer 块分片到多个设备, 以便能够让通常不适合单个设备 GPU 内存的模型运行推理. 对同一工作线程上的连续 transformer 块的推理是分批进行的, 以便最大限度地减少数据传输造成的延迟. |


#### 3.2.6.2 异构推理
-------

[Accelerating Hybrid Inference in SGLang with KTransformers CPU Kernels](https://lmsys.org/blog/2025-10-22-KTransformers/)


| 日期 | 概要 | 论文 / 链接 | 团队 | 描述 |
|:---:|:----:|----------:|:----:|:----:|
| 2024/07 | 异构计算资源混合调度的大模型推理系统 llm.npu | [Fast On-device LLM Inference with NPUs, ASPLOS'2025](https://arxiv.org/abs/2407.05858v2) | 北京大学计算机学院 | 在端设备侧进行高性能的模型推理成为泛在计算环境下一个重要的应用场景. 然而, 即使是专为端侧设备设计的大语言模型(LLM), 如 Gemma-2B 在处理屏幕 UI 理解等任务时, 仍面临预填充阶段的高延迟瓶颈.<br>为了解决这一问题, 团队提出了 llm.npu 系统, llm.npu 是首个基于端侧设备的神经网络处理芯片(NPU) 来进行任务分载, 以降低预填充阶段的延迟/能耗以提升推理任务整体性能的系统, 通过 NPU(整数计算)和 CPU/GPU 上(浮点运算)的内存共享和乱序执行来确保计算精度.<br>1. 在 Prompt 层面, Chunk-sharing graph, 将可变长度的提示词分割为多个固定大小的块, 以保持数据依赖性;<br>2. 在 Tensor 层面, Shadow outlier execution, llm.npu 识别并提取重要的异常值在 CPU/GPU 上处理, 以保证推理的准确性;<br>3. 在 Block 层面, Out-of-order subgraph execution, 根据 Transformer 块的硬件适应性和对精度的敏感性, 将它们灵活调度到 CPU/GPU/NPU上. 实验显示, 在保持精度的同时, 相比 5 个主流的同期主流工作(llama.cpp、TFLite、MNN、MLC-LLM 和 PowerInfer-v2), llm.npu 在可以提升 7.3 到 43.6 倍, 并降低了 1.9 到 59.5 倍的能耗. 该工作为利用端侧异构计算资源来优化 LLM 推理性能探索了全新路径, 也为泛在计算环境下的 LLM 规模化应用提供了有效系统支撑. |
| 2024/07 | HeteroLLM 异构推理框架, CPU 用于调度 GPU 和 NPU, GPU 和 NPU 用于推理 | [HeteroLLM: Accelerating Large Language Model Inference on Mobile SoCs platform with Heterogeneous AI Accelerators](https://arxiv.org/abs/2501.14794) | 论文深入分析了 GPU 和 NPU 的硬件架构, 强调了 NPU 对张量形状敏感的性能特征. 遗憾的是, 现代 LLM 中的某些层(如 FFN-down 层)无法被 NPU 高效处理, 形成显著瓶颈. HeteroLLM 通过利用 GPU 弥补 NPU 的计算限制, 缓解了这些效率问题, 同时解决了 SoC 内存带宽未充分利用和静态图约束等挑战.<br>论文的核心设计理念是 CPU 用于调度 GPU 和 NPU, GPU 和 NPU 用于推理, 具体优化策略如下:<br>1. 计算资源调度: 设计了合理的张量分区求解器. 比如 prefill 和 decode 阶段执行不同的张量划分策略, prefill 阶段, 更多使用 NPU. decode 阶段更多使用 GPU, 根据硬件特性来进行张量的分配. 对于不同异构设备的利用也可以平衡渲染任务和推理任务的 GPU 资源调度. GPU 支持动态 shape 张量的计算优化, NPU 不支持, 所以 NPU 更适合使用固定大小张量的计算. 譬如将 300 的输入序列拆分为 256(NPU) + 44(GPU)来计算. 根据算子特性分配到不同设备进行计算.<br>2. 通过共享内存减少数据拷贝的开销. 苹果 M/A 系列、高通骁龙系列等支持 CPU、GPU 和 NPU 的统一地址空间, 可以通过 OpenCL 在 CPU 和 GPU 之间建立共享内存, 并使用 QNN API 在 CPU 和 NPU 之间建立共享内存, 通过采用 "CL_MEM_USE_HOST_PTR" 标志, 还可以将 NPU 的共享内存映射到 GPU; 另一方面, 通过 CPU 轮询机制实现微妙级别的同步, 在异构设备完成计算后快速通知其他异构设备进行后续执行. 参见 [微信公众号--NerualTalk--HeteroLLM: 利用移动端 SoC 实现 NPU-GPU 并行异构 LLM 推理！以 高通8 Gen 3的NPU GPU为例](https://mp.weixin.qq.com/s/E3yQZZPZwGTYvTiKh0efIQ) |

### 3.2.7 注意力机制
-------

[微信公众号 - 地学 AI 实验室 - 可解释 AI, 在 Transformer 中可视化注意力(附代码)](https://mp.weixin.qq.com/s/vwJEBXCk6GrwN9-BVucoQA)

[LLM 推理的 Attention 计算和 KV Cache 优化: PagedAttention、vAttention 等](https://www.51cto.com/aigc/1703.html)


| 编号 | 时间 | 论文 | 描述 |
|:---:|:----:|:---:|:----:|
|  1  | 2023/09/12 | [Efficient Memory Management for Large Language Model Serving with PagedAttention](https://arxiv.org/abs/2309.06180) | 大型语言模型的高吞吐量服务需要一次批处理足够多的请求. 然而, 现有系统举步维艰, 因为每个请求的键值缓存 (KV 缓存) 内存非常庞大, 并且会动态增长和缩小. 如果管理效率低下, 该内存可能会因碎片和冗余重复而严重浪费, 从而限制批量大小. 为了解决这个问题, 作者提出了 PagedAttention, 这是一种注意力算法, 其灵感来自作系统中的经典虚拟内存和分页技术. 在此基础上, 构建了 vLLM, 可实现 KV 缓存中近乎零的浪费, 以及在请求内和请求之间灵活共享 KV 缓存, 以进一步减少内存使用. |
|  2  | 2024/05/07 | [vAttention: Dynamic Memory Management for Serving LLMs without PagedAttention](https://arxiv.org/abs/2405.04437) | PagedAttention 支持按需分配 GPU 内存以减轻 KV 缓存碎片, 削弱了先前系统中的批大小(以及因此的吞吐量). 但是, 在尝试在运行时分配物理内存时, PagedAttention 最终会将 KV 缓存的虚拟内存布局从连续更改为非连续. 这样的设计会导致不平凡的编程和性能开销. 作者提出了 vAttention, 在减轻物理内存碎片的同时, 保留虚拟内存中 KV 缓存的连续性. 通过使用 CUDA 虚拟内存管理 API 解耦虚拟内存和物理内存的分配来实现这一点, 还引入了各种特定于 LLM 的优化, 以解决 CUDA 虚拟内存支持的局限性. vAttention 是 PagedAttention 的更简单、更便携且高性能的替代方案: 与使用 FlashAttention 和 FlashInfer 的基于 PagedAttention 的内核相比, 它支持各种开箱即用的注意力内核, 并将 LLM 服务吞吐量提高了 1.23 倍. |
|  3 | 2025/02/16 | [Native Sparse Attention: Hardware-Aligned and Natively Trainable Sparse Attention](https://arxiv.org/abs/2502.11089) | 长上下文建模对于下一代语言模型至关重要, 但标准注意力机制的高计算成本带来了重大的计算挑战. 稀疏注意力为在保持模型能力的同时提高效率提供了一个有希望的方向. DeepSeek 提出了 NSA, 这是一种原生可训练的稀疏注意力机制, 它将算法创新与硬件对齐的优化相结合, 以实现高效的长上下文建模. NSA 采用动态分层稀疏策略, 将粗粒度标记压缩与细粒度标记选择相结合, 以保留全局上下文感知和局部精度. 通过两项关键创新推进稀疏注意力设计: (1)通过算术强度平衡算法设计实现了大幅加速, 并针对现代硬件进行了实现优化. (2)实现端到端训练, 在不牺牲模型性能的情况下减少预训练计算. 实验表明, 使用 NSA 预训练的模型在一般基准、长上下文任务和基于指令的推理中保持或超过全注意力模型. 同时, NSA 在解码、前向传播和向后传播的 64k 长度序列上实现了比全注意力的显着加速, 验证了其在整个模型生命周期中的效率. |




### 3.2.8 端云协同
-------

两端各有一个互补的瓶颈: prefill 是算力密集, 端侧 NPU 跑 32K prompt 要几十秒, 云侧只需几百毫秒; decode 是带宽密集, 云端 GPU 被一个长回复锁死几十秒, 并发上不去. 云擅长"起头", 端侧单用户 decode 速度其实跟云差不多——所以让云只做 prefill 然后立刻撤退, 是笔划算买卖.

| 日期 | 概要 | 论文 / 链接 | 团队 | 描述 |
|:---:|:----:|----------:|:----:|:----:|
| 2025/08 | NA | [P/D-Device: Disaggregated Large Language Model between Cloud and Devices](https://arxiv.org/abs/2508.09035) | 云端大模型只负责 prefill 并立刻把首个 token、一份压缩后的"精简提示"掩码和一小段续写 token 发回, 端侧小模型一边匀速播放这些 token 一边在后台完成自己的 prefill, 随后无缝接管全部 decode——全程不传 KV cache, 就把 TTFT 砍掉 60% 以上、云端吞吐提升最高 15 倍. 传的是首 token + prompt 掩码(bitmask)+ 一小段 token, 刻意绕开 KV cache; 要求端云模型同分布/同家族. 对应 PCT 专利 [WO2026157262A1「Inference method and apparatus」](https://eureka.patsnap.com/patent/WO2026157262A1) |
| 2026/09 | NA | 模型每生成一个 token, 内部要构建约一百万个数值(~2MB)的隐藏状态, 最后只从 15 万词表里挑一个 token 输出——离开模型的只有约 17 bit, 2MB 被当场丢弃. 而今天所有多模型协作(子智能体、模型委员会、路由调度)全都建立在这 17 bit 上. 做法是训练一个小型"桥"(bridge), 把发送方模型的 hidden states 直接映射到接收方能吃的表示. 关键点: 两端模型权重完全冻结, 桥是系统里唯一被训练的部分. 大模型只做 prefill, 一个 token 都不生成——读完题就停, 全部生成交给小模型. 演示组合: GLM-5.2(753B)→Qwen-3.5(4B). 参见 [2026/09/09, 知乎-绝密伏击, 让 753B 模型闭嘴, 让 4B 模型回答: Mostik 重构大小模型协作](https://zhuanlan.zhihu.com/p/2081085802336072655)
| 2026/11 | NA | [zhenyi4/platour](https://github.com/zhenyi4/platour) | [2026/11/05, 青稞社区 @qingke_ai, 大模型只负责 prefill、小模型自己 decode, 35B→4B 的成绩超过了 753B→4B 的闭源方案](https://x.com/qingke_ai/status/2118162703768592714) | . 但真正值得看的是他们自己泼的那盆冷水. PLatour 的做法很轻: 收发两端全部冻结, 只训练零初始化的线性桥, 把发送方若干层的隐状态按相对深度投影进接收方的残差流, 之后 decode 完全不碰大模型; 只用一个 GRPO 优化桥参数, 不做对齐、不做蒸馏预热. 支持混合注意力、16K 生成预算, 参数比能拉到 100:1 以上. 数字上, 35B→4B 在公开的数学和代码 benchmark 上超过了 Mostik 报告的 753B→4B; 也扩到了 235B→1.7B 和 397B→4B 这种极端尺寸差. 但这篇最有价值的不是成绩, 是 PACT-Check 这套对照: Dummy Transfer(发送方换成固定模板特征)、Irrelevant Transfer(换成无关问题的表示)、Self-Communication(让接收方自己当发送方)、Trained Receiver(直接对接收方做 LoRA 或全参微调), 再加一个 PACT-Score, 衡量相对最强对照的准确率余量. 结论不客气. 一部分任务上, 把发送方信号换掉、甚至直接训接收方, 也能复现大部分提升; 只有化学推理这类任务, PLatour 的增益超出所有对照. 换句话说, 光看 benchmark 涨分, 证明不了「信息真的传过去了」. 这类跨模型协作最容易被自欺, 他们把「增益到底来自哪」做成了可复现的评估协议, 这比刷榜值钱.  |


### 3.2.9 推理优化 Skill
-------

[](https://github.com/alesha-pro/inference-optimization-playbook)
[](https://github.com/sybil-solutions/inference-optimisation-skill)

[](https://ultrafast-bench.github.io/) 是 naive.ai 推出的一个 Agent 基准: 它不考“模型答题”, 而是考AI Agent 能不能在一夜之间, 把大模型推理引擎写到 1000+ tokens/s, 甚至 24 小时内超越人类专家 SOTA. 口号很直白: Human experts: 54 days. An AI agent: 24 hours.


## 3.3 高性能算子
-------



### 3.3.1 算子库
-------

PaddlePaddle/Anakin
Tencent/ncnn
Tencent/FeatherCNN
dmlc/tvm
ARM-software/ComputeLibrary


[](https://x.com/anshulcreates/status/2117763374352040149)

| 日期 | 概要 | 论文 / 链接 | 团队 | 描述 |
|:---:|:----:|----------:|:----:|:----:|
| 2025/10 | 通过分块量化和查找表等技术, 动态分配推理计算资源, 提升推理性能 |[Scaling LLM Test-Time Compute with Mobile NPU on Smartphones](https://arxiv.org/abs/2509.23324) | NA | 本文指出, NPU 在典型的 LLM 推理过程中, 其计算资源(尤其是矩阵乘法单元)未被充分利用. 为了利用这部分被浪费的计算能力, 论文提出在移动 NPU 上应用并行测试时计算扩展(指在模型推理阶段通过增加计算量来提升性能的技术)技术, 以提升小模型的性能. 然而, 该方法面临着 NPU 固有的挑战, 包括对细粒度量化(分组更小、更精细)的硬件支持不足, 以及通用计算(指不针对特定 AI 任务的常规计算, 如 Softmax 激活函数计算, NPU 在这类计算上效率通常低于专用矩阵计算)效率低下. 为解决这些问题, 论文引入了两项关键技术: 一是硬件感知的分块量化方案, 该方案将分组量化与 NPU 的内存访问模式对齐;<br>二是基于查找表的高效替代方案, 用于处理 Softmax 和反量化等复杂操作. [微信公众号--NerualTalk--端侧 NPU 的 LLM 测试时计算扩展: 硬件感知块量化与 LUT 优化实现 19.0×GEMM与 2.2×Softmax 加速](https://mp.weixin.qq.com/s/QZNb1IZMN8M-X3VW7ZCndQ), [主仓库](https://github.com/haozixu/llama.cpp-npu), [算子库](https://github.com/haozixu/htp-ops-lib) |

### 3.3.2 AI 自动生成算子
-------


| 日期 | 概要 | 论文 / 链接 | 团队 | 描述 |
|:---:|:----:|----------:|:----:|:----:|
| 2026/11 | AI 生成算子 | [ForgeKernel: Self-Evolving Kernels Catching and Surpassing Experts and Agents](https://arxiv.org/abs/2611.04998) | OpenBMB | [2026/10/27, 微信公众号--让你更懂 AI 的 PaperWeekly, 华为三张算子榜被AI「屠」了！](https://mp.weixin.qq.com/s/jpknDSz9hhhniNs8U0uJjg), ForgeKernel 还登顶了两大公开算子榜单: NVIDIA SOL-ExecBench 的 FlashInfer-Bench B200 合集, 以及昇腾 CANNBench 的 A3、950DT、950PR 硬件榜.  |
| 2026/08 | NA | [AsmEvo: Agentic Assembly-Level Optimization of AMD GPU Kernels with Functional Equivalence Verification](https://arxiv.org/abs/2608.20711) | NA | [2026/12/01, 铁锤人 @lxfater, AMD 联合南方科技大学发了个新框架 AsmEvo, 让 AI Agent 不看源码, 直接拆开编译好的 GPU 二进制, 在底层汇编里硬抠出最高 3.88 倍提速！](https://x.com/lxfater/status/2127450430158291147) |

### 3.3.3 FlashAttention
-------

| 日期 | 概要 | 论文 / 链接 | 团队 | 描述 |
|:---:|:----:|----------:|:----:|:----:|
| [](https://github.com/flashinfer-ai/flashinfer) | FlashInfer 是面向大语言模型推理服务的 CUDA GPU 内核库 + 内核生成器, 不是聊天服务器, 也不是完整推理框架; 它给 vLLM、SGLang、TensorRT-LLM 这类引擎提供底层算子的“可组装零件”. 它解决什么问题: LLM 推理里最吃性能的几块——Attention、GEMM、MoE、采样、通信——如果每个框架都手写 CUDA, 重复且难跨架构调优. FlashInfer 用统一 Python API + 多后端 + JIT 生成的方式, 把 Turing 到 Blackwell 的 NVIDIA GPU 都罩住, 按硬件和负载自动挑 FlashAttention-2/3、cuDNN、CUTLASS、TensorRT-LLM 里最合适的后端. |


## 3.4 KVCache 与长上下文
-------

[[LLM 性能优化]聊聊长文本推理性能优化方向](https://zhuanlan.zhihu.com/p/698308542)

[2026/09/13, Dongxi 东锡 NLP @dongxi_nlp, LLM 为什么缓存 K 和 V, 却通常不缓存 Q? ](https://x.com/dongxi_nlp/status/2098945504289669481) 前面从"每层保存自己的 K/V"出发, 通过 6 个问理, 介绍了 KVCache 的原理和计算依赖: ① 每生成一个 token, 都要从头再算吗?  ② 为什么留下 K/V, 却通常不留下 Q? ③Context 变长了, 旧计算为什么仍然有效? ④新 token 到来时, 究竟计算了什么? ⑤ 省下重复计算, 为什么又增加了显存开销? ⑥ 同一份文档, 换个问题, 还能接着用吗?  最后通过第 7 个问题 ⑦如果重新设计 KV 的来源和共享方式呢? 解释了 DeepSeek-V4.1-Flash 的几个变化.

### 3.4.1 KVCache 卸载
-------


| 日期 | 概要 | 论文 / 链接 | 团队 | 描述 |
|:---:|:----:|----------:|:----:|:----:|
| 2026/11/21 | 在 GPU 机密计算下实现了分层 KV 的工作 | [HiPerfCC-KVCache: Accelerating Confidential LLM Serving with Hierarchical KV Caching](https://arxiv.org/abs/2611.28702) | [2026/11/29, Yuvraj singh Bhadoria @YuvrajInfer, HiPerfCC-KVCache 刚刚在 GPU 机密计算下实现了分层 KV 的工作. ](https://x.com/YuvrajInfer/status/2126944552808591725)
| 2026/11/05 | 完整缓存移至主机 DRAM | [FlashOffloading: Low-Latency KV Cache Offloading for Long-Context LLM Serving](https://arxiv.org/abs/2611.07542) | NA | FlashOffloading: HuaWei Ascend 910C 上更快的长上下文推理. FlashOffloading 通过将完整缓存移至主机 DRAM, 同时将频繁访问的令牌保留在加速器内存中, 来解决 KV 缓存内存瓶颈. 关键优化: ① 将 KV 传输与计算重叠; ② 使用热缓存和反向稀疏索引; ③ 减少缓存管理和数据传输延迟. 在 Ascend 910C 上的报告结果: 1.38× 更高的预填充吞吐量;  1.91× 更高的解码吞吐量;  支持 512K 和 1M 令牌上下文. 专为 vLLM-Ascend 构建, 使用华为 Ascend 专用内核, 而非 NVIDIA CUDA. |
| 2026/12/11 | [](https://x.com/ayaangazali/status/2130821040444236276)| 基于 Qwen4-35B-A3B 和 @Alibaba_Qwen 苹果的 MLX @awnihannun 构建. 借鉴了 MSA2、MFlashKV 以及苹果的“快速 LLM in a Flash”的创意. 其工作原理: 每新增一个词, 模型自身的稀疏注意力会选择每层4个词的512个区块. Merc 把完整的缓存放在 SSD 上的一个文件里, 然后只把这些块分页到一个 GPU 池里. 没有二次处理, 没有压缩. [ayaangazali/merc](https://github.com/ayaangazali/merc), [HF, ayaangazali/merc](https://huggingface.co/ayaangazali/merc) |


### 3.4.2 记忆系统
-------

#### 3.4.2.1 MemT
-------

1️⃣ 这是一种记忆机制: 把对话中出现的事实写入模型权重(训练决定的模型本体数值)之外的“状态”数值表中, 而不是写入权重本身
2️⃣ 状态可以保存到文件里, 所以重启服务器后记忆仍然保留
3️⃣ 写入方式是先删除旧内容, 再写入新内容. 之后被更正的事实可以覆盖旧内容
4️⃣ 原版MemT-1.0是从一开始就内置了这套机制的专用模型. 普通市售模型并不自带

[2026/11/24, Berryxia.AI @berryxia, 终于等到真正的记忆模型！554B 的模型, 记忆只有 48 MiB: MemT 1.0 Pro 的取舍！](https://x.com/berryxia/status/2125077988110962757) MemT 1.0 Pro 以 48 MiB/轨迹固定记忆状态, 在 554B 模型上实现长程记忆: 历史再长, 状态不增, 128K 下端到端延迟快约 1.86 倍. 代价是精确回忆弱, LongMemEval-S 仅 33.80, 远低于文本记忆系统. 它适合存经验偏好, 原始记录与审计仍应交由外部存储, 内外分工是当前最务实路径.

[2026/11/29, LORE @LOREbeginning, Qwen也能后装MemT了? ](https://x.com/LOREbeginning/status/2127019981439225925), 将“MemT”这套对话记忆机制移植到了Qwen3.8-27B上, 连记忆召回都已经跑通. Qwen3.8-27B本体没有改动, 只是从外部加上了记忆机制(在 64 层中 16 个常规注意力层挂记忆模块), 自写 llama.cpp 扩展 [MemT fork — llama.cpp with persistent memory](https://github.com/kabedayo/llama.cpp-memt), V100 32GB 上训约 4170 万参数, 状态文件 16.8MB 可存盘重载.  200 条未见样本去上下文纯靠状态召回: 整体 81.5%, 基础 76.7%、覆盖更正 97.8%、无关拒答 100%、空记忆 80.0%、多事实混淆仅 60.0%.  地址定位已达 96.7%, 瓶颈在读取与多事实消歧; 数据来自合成对话、无第三方复现, 不能外推到通用聊天. , [kabe0515/memt-Qwen3.8-27b-nf4-gguf](https://huggingface.co/kabe0515/memt-Qwen3.8-27b-nf4-gguf)

### 3.4.3 长上下文
-------

[2026/10/08, How GPUs Share a Long Context During LLM Inference](https://vincentzed.com/writing/context-parallelism) 这篇文档以 GLM-5.3 在 8 卡上处理 128K 上下文为例, 解释了长文本推理中“上下文并行”为何在 SGLang 里拆成两套几乎独立的实现. 核心原因是两个阶段瓶颈不同: Prefill 计算密集, 需处理 N²/2 个 query-key 对; Decode 受限于显存, 单步仅一个 query, 但要持续保存庞大的 KV Cache, 且张量并行因 MLA 结构和 Indexer 无法分摊这两项开销. Prefill 并行将 prompt 的 query 分给各卡(用 zigzag 或 interleave 布局均衡三角负载), 每层通过 all-gather 同步全量 K/V, 通信量随序列线性增长, 被摊薄的二次计算量所掩盖. Decode 并行则按 token 轮转, 将 KV Cache 切片存储于不同卡(如 8 卡下单卡从 5.4GB 降至 0.7GB), 每层额外引入一个集合通信来合并部分注意力结果. 两者分别降低了首 Token 延迟与单卡显存占用.


| 日期 | 概要 | 论文/链接 | 团队 | 描述 |
|:---:|:----:|:-------:|:----:|:---:|
| 2026-11-16| 以"证明序列 + 原生代码"双形式解耦验证与执行，让内核模块安全注入 eBPF 原生操作，避免改动 Verifier 与 ISA   | [ATC '26, BPF-Ext: Safely Extending the eBPF Compilation Pipeline with Native Operations](https://dl.acm.org/doi/full/10.1145/3828523.3857078) |     UC Santa Cruz | eBPF 因 ISA 可验证性优先、JIT 保持极简，运行耗时可达原生代码两倍，主要失分在"硬件惯用法"（如 64 位旋转在 x86-64 只需 1 条指令，eBPF 却展开成 15 条）。现有思路要么受限于 ISA 生不出缺失指令，要么扩充 ISA/升级 JIT 会扩大 TCB。BPF-Ext 让每个新操作同时提供等价的 vanilla eBPF 证明序列（供 Verifier 检查）与各架构原生机器码（供 CPU 执行），Verifier 永不接触原生码，TCB 仅新增"生成原生码的代码"。实现上复用两条现有指令槽（携 52 位载荷的 sidecar + 调用 BTF stub kfunc 的 call），不碰 ISA 解码；用户态识别器（LLVM 后端 2,126 行 + 独立重写工具 6,967 行）位于 TCB 之外。基于此构建 Kinsn 七类惯用法（rotate、条件选择、位提取、字节序交换、预取、批量拷贝、LEA），等价性由 9,047 行 Lean 4 证明。微基准提速 1.242×/1.222×（x86-64/ARM64），生产应用最高 +12%；同一接口整程序原生化可让 Cilium +19%，但 TCB 更大。局限：约六成性能差距源自全局寄存器分配与跨块融合，超出局部替换能力；模型-代码一致性与预取等微架构效应仍难刻画。 |
| 2025/12/20 | 把文本按“语义单元”做层级压缩的思想  | [PHOTON: Hierarchical Autoregressive Modeling for Lightspeed and Memory-Efficient Language Generation](https://arxiv.org/abs/2512.20687) | 富士通 | PHOTON(Parallel Hierarchical Operation for Top-down Networks)的核心是不改模型权重, 只改推理时的组织方式: 传统 Transformer 把输入当一条扁平 token 序列, 每个 token 都要和全部历史算关系, 长上下文下 KV cache 的搬运成了瓶颈; PHOTON 在编码时把相邻 token 逐层压成更粗的向量, 生成时只更新最粗层的状态、需要细节再往下读, 从而大幅削减 KV cache 流量.  富士通自测在约 100 万 token 上下文下, Laguna S 2.1 吞吐 11.4 倍、Inkling 2 Small 9.3 倍——但这是富士通自己的数据, 且加速比随长度剧烈变化, 短上下文只有 2.7 倍左右. 开源实现 [Altena-Works/Lux](https://github.com/Altena-Works/Lux) Lux 是在推理期对 KV Cache 做2 层级半群合并: 粗层把多个 token 合进 1 个槽位, 细层保留局部展开, 兼顾压缩率与精度.定位是: 在不改动原模型权重(100% 冻结)的前提下, 给现成的 Transformer/GGUF 模型“后挂”一套层级化 KV 压缩 + 超长上下文推理能力. 简单说, 它想让普通开源模型也能像富士通 PHOTON 那样“按语义层级压缩上下文”, 但走的是非破坏式 retrofit(后装)路线, 而不是重训模型. [kiyo2010/Fujitsu-Kozuchi-PHOTON-Rebuilt-Ver](https://github.com/kiyo2010/Fujitsu-Kozuchi-PHOTON-Rebuilt-Ver) 把兼容的 GGUF 文本模型转换成 .photon 包, 然后在本地跑起来 |

# 4 分析工具
-------

| 编号 | 内容 | 详情 |
|:---:|:----:|:---:|
|  1  | [Interactive Tools for machine learning, deep learning, and math](https://github.com/Machine-Learning-Tokyo/Interactive_Tools) | 用于机器学习、深度学习和数学运算的交互式工具. |
|  2  | [Visual Guides to understand the basics of Large Language Models](https://towardsdatascience.com/visual-guides-to-understand-the-basics-of-large-language-models-0715701bdd20) | 一系列工具与文章的汇编, 直观易懂地解读复杂的 AI 概念. 译文 [深入浅出: 大语言模型的视觉解析 [译]](https://baoyu.io/translations/llm/visual-guides-to-understand-the-basics-of-large-language-models). |
|  3  | [MLVisuals](https://github.com/dair-ai/ml-visuals) | [科研必备——上手 ML Visuals - 神经网络画图神器](https://blog.csdn.net/weixin_43499292/article/details/127030792) |

## 4.1 Tokenizer
-------

### 4.1.1 Token 计算器
-------

| 编号 | 工具 | 团队 | 详情 |
|:---:|:----:|:---:|:---:|
|  1  | 灵积 Token 计算器 | 阿里 | [阿里 / DashScope 模型服务灵积 / Token 计算器](https://dashscope.console.aliyun.com/tokenizer) |
|  2  | OpenAI/Token 计算器 | OpenAI | [OpenAI/Token 计算器](https://platform.openai.com/tokenizer) |

### 4.1.2 Tokenizer
-------

[大模型分词: sentencepiece vs titoken](https://zhuanlan.zhihu.com/p/691609961)
[tokenizer(一)训练一个 LLM 分词器](https://zhuanlan.zhihu.com/p/688792019)
[Tokenizer 的系统梳理, 并手推每个方法的具体实现](https://cloud.tencent.com/developer/article/2327739)
[各种中文分词工具的使用方法](https://blog.csdn.net/PolarisRisingWar/article/details/125388765)
[五款中文分词工具在线 PK: Jieba, SnowNLP, PkuSeg,THULAC, HanLP](https://zhuanlan.zhihu.com/p/64409753)

| 编号 | 分词器 | 团队 | 详情 |
|:---:|:-----:|:----:|:---:|
|  1  | [sentencepiece](https://github.com/google/sentencepiece) | Google | Unsupervised text tokenizer for Neural Network-based text generation.<br>SentencePiece 是谷歌开源的针对 NLP 场景提取词汇表 tokenizer 的开源项目, 它是谷歌推出的子词开源工具包, 其中集成了 BPE、ULM 子词算法. 除此之外, SentencePiece 还能支持字符和词级别的分词. 更进一步, 为了能够处理多语言问题, sentencePiece 将句子视为 Unicode 编码序列, 从而子词算法不用依赖于语言的表示.<br>SentencePiece 提出的目的是在给定词汇表大小的前提下, 最大化词表信息编码 (词频 + 多样性)subword 编码. 比如英语中的 simple 和 simplify 这两个词意思是一样的, 是为了适应语法需求而有的变化, 所以使用独立的 token 对这两个单词编码是有冗余的, 另外一种场景是, 词频不一样, 有常用汉字一说, 也有常用英语单词一说. 出现较少的词使用独立的 token 在训练的时候相比其他高频词由于出现的太少而造成深度学习 (信息压缩) 这一过程容易丢失该信息. |
|  2  | [huggingface/tokenizers](https://github.com/huggingface/tokenizers) | Hugging Face | NA |
|  3  | [openai/tiktoken](https://github.com/openai/tiktoken) | OpenAI | [OpenAI 开源 GPT-2 的子词标记化神器——tiktoken, 一个超级快的(Byte Pair Encoder, BPE)字节对编码 Python 库](https://zhuanlan.zhihu.com/p/592399697), [OpenAI 大模型高效 Tokenizer: tiktoken](https://zhuanlan.zhihu.com/p/631840697) |
|  4  | [mlc-ai/tokenizers-cpp](https://github.com/mlc-ai/tokenizers-cpp) | mlc-ai | 一个跨平移台的 C++ 分词器, 包装并 bind 了 HuggingFace 以及 sentencepiece, 并提供了最小的通用 C++ API. |
|  5  | [rust-tokenizers](https://github.com/guillaume-be/rust-tokenizers) | guillaume-be | Rust-tokenizers 是一个高性能的 tokenizer 库, 支持多种现代语言模型, 包括 WordPiece、Byte-Pair Encoding (BPE) 和 Unigram (SentencePiece) 模型. 这些 tokenizer 广泛应用于自然语言处理领域, 特别是在 transformer 架构中. |
|  6  | [OpenNMT/Tokenizer](https://github.com/OpenNMT/Tokenizer) | OpenNMT | 一个快速, 通用, 可定制的文本分词器, 支持 C++/Python, 依赖最小. 提供了多种功能, 包括可逆分词, 子词分词, 高级文本分段, 大小写管理以及保护序列等. |


## 4.2 可视化工具
-------

[2026/09/12, SCR @SCR01111, 17 visual resources that make AI concepts MUCH easier to understand 📌](https://x.com/SCR01111/status/2098796099980914725)

### 4.2.1 推理可视化
-------

| 编号 | 工具 | 团队 | 详情 |
|:---:|:----:|:---:|:---:|
|  1  | [Gemma Scope](https://www.163.com/dy/article/J8GVD23005566WT8.html) | Google DeepMind | [Google DeepMind 发布大模型可视化工具 Gemma Scope](https://www.163.com/dy/article/J8GVD23005566WT8.html) |
|  2  | [Inspectus](https://github.com/labmlai/inspectus) | labmlai | [探索语言模型的奥秘 - 体验 Inspectus 的强大视觉洞察力](https://github.com/labmlai/inspectus) |
|  3  | [Transformer Explainer](https://github.com/poloclub/transformer-explainer) | poloclub |  通过互动可视化的方式了解生成式 AI 中 Transformer 的工作原理. 他在浏览器中实时运行一个 GPT-2 模型, 允许用户使用自己的文本进行试验, 并实时观察 Transformer 的内部组件和操作如何协同工作来预测下一个 Token, 在线体验地址 [transformer-explainer/](https://poloclub.github.io/transformer-explainer) |
|  4  | [BertViz](https://github.com/jessevig/bertviz) | Jessevig | 使用交互式的方式, 可视化 Transformer 语言模型 (如 BERT, GPT2) 的注意力机制, 可在 Jupyter 或 Colab 中运行, 通过简单的 Python API 支持大多数 Hugging Face 预训练模型 (如 BERT, GPT2, T5 等), BertViz 扩展了 Llion Jones 的 Tensor2Tensor 可视化工具, 提供了头视图, 模型视图, 神经元视图等多个不同的可视化方式, 每个视图都提供了一个独特的视角来了解注意力机制. 参见 [2019/04/11, Human-Computer Interaction (cs.HC), Visualizing Attention in Transformer-Based Language Representation Models](https://arxiv.org/abs/1904.02679) 和 [可解释 AI, 在 Transformer 中可视化注意力(附代码)](https://mp.weixin.qq.com/s/vwJEBXCk6GrwN9-BVucoQA). |
|  5  | [LLM Visualization](https://github.com/bbycroft/llm-viz) | bbycroft | 将 Transformer 原理的详细细节通过交互可视化的方式一步步显示出来, 详细的展示了每一步的数学原理, 模型的网格结构, 参数构造的运行过程, 可以精确到每一步观察大模型运行的运算以及数据的变化. 作者的 [仓库 bbycroft/llm-viz](https://github.com/bbycroft/llm-viz) 以及 [在线演示地址 bbycroft.net/llm](https://bbycroft.net/llm), [@HansChanX](https://x.com/HansChanX) LLM 可视化演的中文翻译版本: [仓库 czhixin/llm-viz-cn](https://github.com/czhixin/llm-viz-cn) 以及 [示](https://llm-viz-cn.iiiai.com/llm). 其他 [Vaaaas/llm-viz-CN](https://github.com/Vaaaas/llm-viz-CN), 知乎报道 [矩阵模拟！Transformer 大模型 3D 可视化, GPT-3、Nano-GPT 每一层清晰可见](https://zhuanlan.zhihu.com/p/670287271) |
|  6  | [Machine-Learning-Tokyo/Interactive_Tools](https://github.com/Machine-Learning-Tokyo/Interactive_Tools) | Machine-Learning-Tokyo | 这个项目收集了各种用于机器学习、深度学习和数学的交互式工具. |
|  7  | [hahnyuan/LLM-Viewer](https://github.com/hahnyuan/LLM-Viewer) | hahnyuan | 一个可视化语言与学习模型 LLMs 并分析在不同硬件平台上性能的工具. 可以进行网络级分析, 考虑峰值内存消耗和总推理时间成本等因素. 使用 LLM-Viewer, 可以获取 LLM 推理和性能优化的宝贵见解. 可以在 Web 浏览器或者命令行(CLI) 工具中使用. 在线体验地址 [LLM-Viewer Web](http://llm-viewer.com). 参见论文 [LLM Inference Unveiled: Survey and Roofline Model Insights](https://arxiv.org/abs/2402.16363). |
|  8  | [A collection of my study notes for learners](https://www.k-a.in/notes.html) | k-a.in | Transformer/MoE Visualized |
|  9  | [CNN Explainer](https://poloclub.github.io/cnn-explainer) | poloclub | CNN Explainer: 卷积神经网络可视化, 可交互有细节, 卷积激活池化一目了然, 该项目用 TensorFlow.js 加载一个 10 层的预训练模型, 相当于在浏览器上跑一个 CNN 模型, 可以了解 CNN 的处理过程. 这个网页工具还可以实现交互,  只要点击其中任何一个格子—CNN 中的 "神经元", 就能显示它的输入、经过的变化, 甚至连每一次卷积运算都能看得清清楚楚. [poloclub/cnn-explainer](https://github.com/poloclub/cnn-explainer), 参见论文 [CNN Explainer: Learning Convolutional Neural Networks with Interactive Visualization](https://arxiv.org/abs/2004.15004) |
|  10 | [PyTorch 可视化工具介绍](https://zhuanlan.zhihu.com/p/658596017) | NA | PyTorch 可视化工具介绍. |
|  11 | [attentionmech/mav](https://github.com/attentionmech/mav) | attentionmech | 一款可视化大模型内部工作原理的工具, 帮助用户更好的理解和分析模型在生成文本时的内部魔偶快, 包括注意力分布, 预测概率等. 参见 [知识图谱 + 知识库 RAG 项目 Yuxi-Know 及大模型推理内部可视化工具 OpenMAV 实现拆解](https://zhuanlan.zhihu.com/p/1893668626810270690) |
|  12 | Logit Lens | NA | [2023/03/14, Eliciting Latent Predictions from Transformers with the Tuned Lens](https://arxiv.org/abs/2303.08112), [AlignmentResearch/tuned-lens](https://github.com/AlignmentResearch/tuned-lens) 和 [2025/02/24, LogitLens4LLMs: Extending Logit Lens Analysis to Modern Large Language Models](https://arxiv.org/abs/2503.11667), [zhenyu-02/LogitLens4LLMs](https://github.com/zhenyu-02/LogitLens4LLMs), 其他 [SullivanCastro/Logit-Lens](https://github.com/SullivanCastro/Logit-Lens), [arnab-api/Logit-Lens-Interpreting-GPT-2](https://github.com/arnab-api/Logit-Lens-Interpreting-GPT-2), [msakarvadia/Attentionlens](https://github.com/msakarvadia/Attentionlens) |
|  13 | [ReasonGraph](https://github.com/ZongqianLi/ReasonGraph) | NA | [ReasonGraph: Visualisation of Reasoning Paths](https://arxiv.org/abs/2503.03979) |
|  14 | [torchvista](https://github.com/sachinhosmani/torchvista) | 可视化交互式工具, 可以直接在 NodeBook 中可视化 PyTorch 模型的前向传播过程. 支持拖拽 / 缩放等交互, 并且可以在出现错误时进行部分可视化, 用户可直接点击节点查看参数和属性信息. |
|  15 | [NN-SVG/](http://alexlenail.me/NN-SVG) | NA | [介绍两款生成神经网络架构示意图的工具: NN-SVG 和 PlotNeuralNet](https://blog.csdn.net/weixin_41896770/article/details/132733991) |
|  16 | [Machine Learning Visualized](https://ml-visualized.com) | 机器学习入门时最常遇到的困境是什么? 要么是教程内容空洞无物, 看完依然不得要领; 要么是直接抛出代码, 运行后仍不理解其内在逻辑. [Machine Learning Visualized](https://github.com/gavinkhung/machine-learning-visualized), 它将算法的训练过程以可视化方式呈现, 权重如何更新、模型如何收敛, 都直观展示, 没有隐藏. 获得的内容包括: 1️⃣ 神经网络、逻辑回归、感知器的完整实现; 2️⃣ 从第一性原理出发的推导过程, 公式步骤完整; 3️⃣ 交互式笔记本, 可实时调整参数观察变化; 4️⃣ 涵盖PCA、K-means、梯度下降等核心算法;  |
|  17 | [AttentionViz]() |  |
|  18 | [DODRIO](https://poloclub.github.io/dodrio) |[DODRIO: Exploring Transformer Models with Interactive Visualization](http://arxiv-download.xixiaoyao.cn/pdf/2103.14625.pdf), [【NLP】可交互的 Attention 可视化工具！我的 Transformer 可解释性有救了? ](https://blog.csdn.net/fengdu78/article/details/116617948) |
|  19 | [AttentionViz]() | NA | [AttentionViz: A Global View of Transformer Attention](https://arxiv.org/abs/2305.03210), [CSDN-AttentionViz: A Global View of Transformer Attention 论文学习, 可视化、了解 Transformer 中的注意力机制](https://blog.csdn.net/weixin_48334973/article/details/137968878), [AttentionViz: 一个可视化 Transformer 注意力机制的强大工具](https://www.dongaigc.com/a/attentionviz-visualizing-transformer-attention)<br>AttentionViz 的核心理念是将 Transformer 模型中用于计算注意力的查询 (query) 和键 (key) 向量进行联合嵌入可视化. 与以往的注意力可视化技术不同, AttentionViz 能够分析多个输入序列的全局模式, 为研究人员提供了一个前所未有的视角来理解模型的内部运作. |
|  20 | [nndeploy](https://github.com/nndeploy/nndeploy) | NNDeploy | 基于工作流的多平台 AI 部署工具, 简化 AI 模型的部署流程. [nndeploy: 易用、高性能、支持多端的 AI 推理部署框架](https://zhuanlan.zhihu.com/p/1913542783903438653). |
|  21 | [how-llms-work](https://github.com/ynarwal/how-llms-work) | 一个可视化、互动的大型语言模型构建指南——从原始互联网文本到对话式助手. [在线网站](https://ynarwal.github.io/how-llms-work) |
|  22 | [LLM Visualized](https://www.llm-visualized.com) |
|  23 | [](https://www.llmviz.studio) |
|  24 | [](https://github.com/sachinhosmani/torchvista) |
|  25 | [](https://github.com/ImagineAILab/ai-by-hand-excel) |
|  26 | [Awesome LLM Interpretability ](https://github.com/JShollaj/awesome-llm-interpretability) | 大语言模型内部是如何工作的, 为什么会产生幻觉, 为什么有时答非所问, 想深入了解这些. Awesome LLM Interpretability 这份资源合集, 提供一整套拆解 AI 黑盒的系统路径. 涵盖从注意力可视化、神经元分析到稀疏自编码器等研究方向, 帮我们了解大语言模型全貌. 还收录了 TransformerLens、LIT 可视化平台、Neuron Viewer 等大量可视化调试工具. 同时整理了可解释性、特征稀疏性、知识编辑等方向的论文, 并附带相关学习讨论入口.  |
|  27 | [2020/12/17, Jay Alammar, Interfaces for Explaining Transformer Language Models](https://jalammar.github.io/explaining-transformers), [2026/07/09, 微信公众号-精博士小酒馆, 解释 Transformer 语言模型的交互界面](https://mp.weixin.qq.com/s/Ti63Dg3ACtv3W9SUWO1nIA)<br>[2021/01/19, Jay Alammar, Finding the Words to Say: Hidden State Visualizations for Language Models](https://jalammar.github.io/hidden-states). [2026/07/10, 微信公众号-精博士小酒馆, 语言模型的隐藏状态可视化](https://mp.weixin.qq.com/s/5FAO57YCl_MNaJ_9sDTxaw)<br>[2018/06/27, The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer) |
|  28 | [Ecco: An Open Source Library for the Explainability of Transformer Language Models](https://aclanthology.org/2021.acl-demo.30.pdf) | [2026/07/09, 微信公众号--精博小酒馆, 解释 Transformer 语言模型的交互界面](https://mp.weixin.qq.com/s/Ti63Dg3ACtv3W9SUWO1nIA)<br>[2026/07/10, 微信公众号--精博小酒馆, 语言模型的隐藏状态可视化](https://mp.weixin.qq.com/s/5FAO57YCl_MNaJ_9sDTxaw)官网地址 [eccox](https://www.eccox.io), 仓库地址 [jalammar/ecco](https://github.com/jalammar/ecco), 手册 [Welcome to Ecco](https://ecco.readthedocs.io/en/main). |
|  29 | [LM Transparency Tool: Interactive Tool for Analyzing Transformer Language Models](https://arxiv.org/abs/2404.07004) |
|  30 | [3Blue1Brown](https://www.3blue1brown.com/?topic=neural-networks) |
|  31 | [TensorFlow Playground](https://playground.tensorflow.org) | 更改数据集、层、神经元、激活函数、学习率和正则化, 然后观看网络训练时决策边界的变化. 它使欠拟合、过拟合和模型容量变得可见. |
|  32 | [Google PAIR - AI Explorables](https://pair.withgoogle.com/explorables) |
|  33 | [Distill](https://distill.pub) |
|  34 | [Transformers & LLMs](https://www.abhik.ai/concepts/category/transformers) |
|  35 | [A Visual Guide to Attention Variants in Modern LLMs](https://magazine.sebastianraschka.com/p/visual-attention-variants) |
|  36 | [A Visual Guide to Mixture of Experts (MoE)](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mixture-of-experts) |
|  37 | [modular/LLM Inference Handbook](https://handbook.modular.com/llm-inference-basics/what-is-llm-inference) |
|  38 | [Apple Embedding Atlas/Embedding Atlas Scalable, Interactive Visualization](https://apple.github.io/embedding-atlas) |
|  39 | [Diffusion Explainer](https://poloclub.github.io/diffusion-explainer) |
|  40 | [Neuronpedia](https://www.neuronpedia.org) |
|  41 | [Seeing Theory](https://seeing-theory.brown.edu/basic-probability/index.html) |
|  43 | [GAN Lab](https://poloclub.github.io/ganlab) |
|  44 | [Abhik Sarkar's Transformer Visualizations](https://www.abhik.ai/concepts/category/transformers) |
|  45 | [A Visual Guide to Mixture of Experts (MoE)](https://www.maartengrootendorst.com/blog/moe) |
|  46 | [Embedding Atlas: Low-Friction, Interactive Embedding Visualization](https://machinelearning.apple.com/research/embedding-atlas) |
|  47 | [Diffusion Explainer](https://poloclub.github.io/diffusion-explainer) |
|  48 | [Neuronpedia](https://www.neuronpedia.org) | 探索模型内部结构、特征、激活函数和可解释性. |
|  49 | [lyramakesmusic/neuron-explorer](https://github.com/lyramakesmusic/neuron-explorer) | [2026/11/28, lifcc @mylifcc, 每天都在调大模型, 但它在回答问题时, 内部每一层神经元到底在激活什么特征? 如果手动把某几个神经元拉高或清零会发生什么? 开源项目 neuron-explorer 把 Qwen3.5-4B 放在了显微镜下](https://x.com/mylifcc/status/2126436403055595959). 它的三个核心能力设计得很直接: • 全层神经元激活实时热力透视: 直观看到每个 Token 触发的内部通路; • 干预优先(Steering-First)设计: 直接在 UI 滑块上对特定神经元施加正负干预, 当场对比输出变化; • 4B 尺寸单机流畅运行: 无需庞大的算力集群即可在本地做可解释性实验. 想直观理解大模型内部特征表征、测试提示词之外的特征引导(Activation Steering), 亲手拨动几个神经元比看十篇综述都直接. |

### 4.2.1 训练可视化
-------

| 编号 | 工具 | 团队 | 详情 |
|:---:|:----:|:---:|:---:|
|  50 | [ninetyhe-90/training-explore](https://github.com/ninetyhe-90/training-explore) | 把大模型训练过程变成可以播放、单步和逐项核对的学习实验. 不是术语卡片, 也不是让图标沿连线移动. 直接观察 Token、矩阵、注意力权重、残差、FFN、Logits 和损失怎样变化.  [2026/11/05, ninety是九零 @_ninetyhe, 兄弟们, 自费100万 Token 做了个可以动画学大模型训练的网站！](https://x.com/_ninetyhe/status/2118146282703241534). 告别传统Transformer看书学习方式, 现在Token怎么进模型、注意力怎么算、Loss怎么出来, 直接点播放就能看. 每一步的矩阵和概率也能展开核对.  |
|  51 | [](https://github.com/levmanovich/manovich-interactive) | Lev Manovich 的「交互式文化可视化工具 + 视觉论文」集合, 核心定位: 把文化研究、媒体理论、文本/图像分析, 做成直接在浏览器里跑、不用装环境、不传服务器的可视化工具. 仓库里有什么: ① ImagePlot 2: 上传一堆图片 → 自动提取视觉特征(亮度、饱和度、色调、对比度等)→ 用散点图 + PCA / t-SNE / UMAP 看图像集合的结构、聚类、演变. ② Text Time-lapse: 导入你写文章时的多个版本(.txt/.md/.docx)→ 可视化“文本是怎么一点点改出来的”, 可逐版看增删改, 还能 3D 堆叠+动画播放. 文件只在本地读取. ③ MoMA Artist Networks: 基于 MoMA 1929–1990 展览数据, 看艺术家共现网络, 按年代/地区/性别筛选. ④ How Photography Was Reinvented 43 Times: 摄影史交互时间线: 从 1820s 到 AI 生成时代的关键技术节点. |
|  52 | [关于 LoRA 微调的可视化指南](https://huggingface.co/spaces/webgpu-kernels/LoRA-Guide) |

## 4.3 评测平台
-------

| 编号 | 工具 | 团队 | 详情 |
|:---:|:----:|:---:|:---:|
|  1  | [EleutherAI/lm-evaluation-harness](https://github.com/EleutherAI/lm-evaluation-harness) | EleutherAI | 统一的测试框架, 用于测试生成式语言模型在各种不同的评估任务上的表现. 它提供了超过 60 个标准的学术基准测试, 支持多种模型类型和推理服务器, 并且具有灵活的配置和扩展性. 该项目被广泛用于论文研究和工业应用. |



# 5 基础理论
-------


## 5.1 基础理论汇总
-------


### 5.1.1 模型结构基础
-------

| 项目 | 描述 |
|:---:|:---:|
| [](https://learning-machines.ftl.cc/) | Llama 3 8B 和 Qwen 4 35B 的可视化呈现, 真实架构, 真实矩阵乘法. [Llama 3 8B](https://learning-machines.ftl.cc/llama3-transformer/) 查看 Llama 3 8B 的全部 32 个图层, 然后通过一个图层进行动画矩阵数学操作: 训练、预填充和解码. 查看 [Qwen4-35B-A3B](https://learning-machines.ftl.cc/qwen4-35b/) 的全部 40 层、门控 DeltaNet 和 Sparse Attention, 然后通过动画矩阵数学逐步浏览每种类型: 训练、预填充和解码.
| [LLM Architecture Gallery, A curated reference for modern language-model architectures](https://sebastianraschka.com/llm-architecture-gallery) | [Sebastian Raschka](https://x.com/rasbt) 推出的大语言模型架构图视觉画廊, 这是一个精选的视觉和技术参考, 比较了现代纯文本语言模型、注意力机制和上下文长度. GitHub 地址 [rasbt/llm-architecture-gallery](https://github.com/rasbt/llm-architecture-gallery), 它将每个模型的元数据组织在 models.yml 中, 用于画廊卡片, 并将存储库发布为轻量级的公共数据导出, 而不是完整的网站实现. 主要特性: ① 使用 models.yml 作为画廊卡片的每个模型元数据源. ② 为每个模型条目包含图像路径. ③ 在模型元数据中记录日期. ④为模型条目提供事实表字段. ⑤ 将相关链接与每个模型的元数据一起存储. [RSS 源](https://sebastianraschka.com/llm-architecture-gallery/rss.xml). |



### 5.1.2 训练理论基础
-------

| 项目 | 描述 |
|:---:|:---:|
| [](https://github.com/luka0x12/Lyra) | [2026/12/03, 摩西 @dapeng667, 有个 14 岁的哥们, 靠一张只有 8G 显存的 RTX 3060 Ti, 从零训出了一个 3.26 亿参数的语言模型. ](https://x.com/dapeng667/status/2128425257556152634)
| [](https://github.com/allenai/olmicro) | Olmicro: 2026 版 Pythia, 给小实验室的真家伙. 想自己动手训模型的人, 终于等来了 2026 版的 Pythia. Ai2 发布 Olmicro: 五个全开源小模型, 275M 到 2.7B, 权重、训练数据、代码、评测结果全公开, 还附了 1,707 个训练中途的检查点. 架构是亮点: 80% 是 Gated DeltaNet 循环层, 20% 全注意力, 干脆不要位置编码, 64k 上下文不用 RoPE 重缩放. 效果: 2.7B 在 64k 上下文下只占 1.55GB 上下文内存, MATH-500 经 RL 后从 37.4% 涨到 77.3%.  |
| [](https://github.com/jingyaogong/minimind) | 此开源项目旨在完全从 0 开始, 仅用 3 块钱成本与 2 小时训练时间, 即可训练出规模约为 64M 的超小语言模型 MiniMind.  |
| [](https://github.com/logitcai/tinybrain) | tinybrain 把一个中文小模型从数据集、分词器一路做到强化学习, 代码和数据全部开源. tinybrain 的作者在 GitHub 简介里写着自己是一名中学生, 11 月 19 日刚在 ModelScope 放出 Small 和 Medium 两个对话研究权重. 学大模型的人大多卡在同一个地方: 教程要么只讲原理, 要么直接甩一个训好的权重, 中间数据怎么攒、分词器怎么训、预训练和对齐怎么接起来, 全是黑箱. tinybrain 把这条链路整个摊开了: 数据集来自 26 个公开来源, 按 nano、mini、base、full 分四档, 最大一档约 600 亿 token; 分词器、模型结构、SFT、多老师蒸馏, 到 GRPO 一类的强化学习, 全在一个仓库里. 按 README 的实测速度, 一张 RTX 5070 Ti 16GB 预训练最小一档约 4 小时, mini 档约 20 小时, 普通玩家也够得着. 别指望拿它当聊天助手, README 写得很实在: 90 道开发题每题答两次, Small 可用回答 13/180, Medium 29/180, 定位就是研究权重. 想看懂大模型是怎么从零长出来的, 这个仓库比十篇科普都管用. |
| [](https://github.com/karpathy/nanochat) | nanochat 是 Andrej Karpathy 开源的极简、可魔改的全栈 LLM 训练/推理实验套件, 口号是 "The best ChatGPT that $100 can buy". 它不是推理引擎(和你前面看的 YASAKANI、ROSS 都不同类), 而是从零训练出一个能聊的小模型的完整脚手架: 分词器 → 预训练 → mid-training → SFT → 可选 RL → 评测 → CLI/Web 聊天, 全跑在单个 GPU 节点上, 代码量不到一万行. |
| [方小闲 Alexis @burningalexis, 后训练数据、SFT 与 Benchmark: 大模型能力是怎么"练"出来的](https://x.com/burningalexis/status/2127094438774382919) | 大模型能力差距如今主要取决于后训练. Benchmark 不参与训练却决定方向, 暴露模型短板; 后训练数据是唯一能力增量来源, 针对性补短板数据决定涨分上限; SFT 只是拟合数据、固化能力的工具, 本身不产生能力. 三者构成"评测定义数据、数据经 SFT 固化、再回评测验证"的迭代闭环. 因此后训练拼的不是数据量或训练轮次, 而是对短板的判断与数据的精准度, 同时警惕榜单虚高与过拟合. |
| [How to Train Your GPT](https://github.com/raiyanyahya/how-to-train-your-gpt) | 这是一本 12 章、7500 行+的互动教材, 教你如何从零开始构建、训练和运行现代语言模型. 除了章节外, 还有 15 个独立的主题解释, 深入介绍了所有技巧: RoPE、attention、RMSNorm、SwiGLU、KV 缓存、AdamW、混合精度等. 每个解释器都遵循相同的风格. [从零训练你的 GPT(How to Train Your GPT 中文版)](https://github.com/l0K1ngg/how-to-train-your-gpt-zh) |
| [Train and Fine-tune GGUFs](https://unsloth.ai/docs/get-started/fine-tuning-llms-guide/gguf-training) | Unsloth 让 8GB 显存本地微调 Qwen4, 现成 GGUF 直接开训, 显存大降、loss 几乎不涨, 支持稠密和 MoE. 桌面版、免费 Notebook、代码三路上车. 坑: 需 32GB 内存、掉 SSD 会变慢、2-bit 别跨档、Mac 先观望.  |

### 5.1.3 推理理论汇总
-------



| 项目 | 描述 |
|:---:|:---:|
| [mlabonne/llm-course](https://github.com/mlabonne/llm-course) | 大型语言模型课程. |

| [HqWu-HITCS/Awesome-Chinese-LLM](https://github.com/HqWu-HITCS/Awesome-Chinese-LLM) | 整理开源的中文大语言模型, 主要关注规模较小, 可私有化部署, 训练成本较低的模型. 包括底座模型, 垂直领域微调以及应用, 数据集合教程等内容 |
| [km1994/nlp_paper_study](https://github.com/km1994/nlp_paper_study) | 该仓库主要记录 NLP 算法工程师相关的顶会论文研读笔记. |
| [NexaAI/Awesome-LLMs-on-device](https://github.com/NexaAI/Awesome-LLMs-on-device) | 汇总了端侧 AI 的相关架构和优化技术, 包括前言的论文研究. |
| [wdndev/llm_interview_note](https://github.com/wdndev/llm_interview_note) | 主要记录大语言大模型 (LLMs) 算法(应用) 工程师相关的知识及面试题. |
| [冬于的博客 - Transformer/BERT / 实战](https://ifwind.github.io/2021/08/31/Transformer-BERT-%E5%AE%9E%E6%88%98) | 通过大量图讲述 Transformer 架构 |
| [浅显易懂地介绍 llm.c [译]](https://baoyu.io/translations/llm/explaining-llm-c-in-layman-terms) | [Explainable Language Models: Existing and Novel Approaches](https://twitter.com/karpathy/status/1778153659106533806) 的译文, 参见 [karpathy/llm.c](https://github.com/karpathy/llm.c). |
| [DefTruth/Awesome-LLM-Inference](https://github.com/DefTruth/Awesome-LLM-Inference) | 收集了大量 LLM 推理相关的论文和仓库, 涵盖了并行计算, 量化压缩, 注意力机制优化, 上下文管理等. |
| [SylphAI-Inc/llm-engineer-handbook](https://github.com/SylphAI-Inc/llm-engineer-handbook) | NA |
| [《动手学大模型》系列编程实践教程](https://github.com/Lordog/dive-into-llms) | 《动手学大模型》系列编程实践教程, 由上海交通大学《自然语言处理前沿技术》(NIS8021)、《人工智能安全技术》课程(NIS3353)讲义拓展而来(教师: 张倬胜), 旨在提供大模型相关的入门编程参考. |
| [大型语言模型的强化学习, 2025年春季](https://ernestryu.com/courses/RL-LLM.html) | 加州大学这课, 理论+实战, 把 RL 和 LLM 训练从零到一拆成渣. 教你 MDP、PPO 算法、RLHF 全流程, 还有 Jupyter 代码实操. UCLA教授主讲, 视频+作业都有, 学完直接上手. |
| [深度学习笔记](https://github.com/jshn9515/deep-learning-notes) | 《动手学深度学习》是很好的入门书, 但更新速度已经有些跟不上这个领域的发展. Transformer 之后, CLIP、Diffusion、vLLM 等等内容越来越多, 网上资料虽然丰富, 却很零散, 今天看 Attention, 明天学 LoRA, 后天又去读扩散模型. 最后留下的往往只是碎片, 很难真正串成体系. |
你不会只读到关于变形金刚的介绍. 你会自己写每一行: 分词器、嵌入、注意、训练循环、推理引擎. 每一行都有注释说明它的用途和存在原因. |
| [深度学习论文精读](https://github.com/mli/paper-reading) | 沐神逐段精读深度学习经典和新论文, 录成视频讲解, 已更新 3 年多. 项目收录了 GPT-4、Llama 3.1、Sora、DALL·E 2、Instruct GPT、Whisper、Chain of Thought 等重磅论文的精读视频, 每个视频都是 1 小时左右的深度讲解, 逐段拆解论文内容. 视频同步更新在 B 站和 YouTube, 还包括多模态论文串讲、CLIP 改进工作串讲等系列内容. 除了论文精读, 还有大模型时代下做科研的思路分享、研究方法论等内容. 适合想深入理解经典论文、跟进前沿进展的 AI 研究者和开发者. |
| [duoan/TorchCode](https://github.com/duoan/TorchCode) | 开源题库 TorchCode: 把"手写深度学习算子"做成 LeetCode 式训练. 基于 Jupyter, 精选 40 题: 从基础算子 → Attention → 完整 Transformer → 训练优化. ⚡ 自动评测: 实时核对输出、梯度流、数值稳定性. 💡 卡住看提示, 做完看参考实现. 🚀 Docker 一键起 / Hugging Face 在线跑 / Google Colab 直接开刷. |
| [v9ai/ai-engineer-roadmap](https://github.com/v9ai/ai-engineer-roadmap) | 学 AI 工程的资料散落在各处, 缺乏一条从基础到生产的清晰路径. 这个项目整理了 108 节课、15 个主题, 做成了一个带搜索、知识图谱和 AI 辅导的在线学习平台. 这套 AI 工程课程体系, 内容从 Transformer 底层一直讲到怎么在生产环境部署 RAG 和 Agent. 课程本身用语义搜索和全文搜索双引擎做检索, 知识图谱把概念按前置/后续关系连起来. |
| [AI Engineering from Scratch](https://aiengineeringfromscratch.com) | [Learn it. Build it. Ship it for others.](https://github.com/rohitg00/ai-engineering-from-scratch), [2026/11/21, umxss @bkdgiffug,  想系统学习 AI 工程? 这个开源课程从底层带你动手实现.  提供了 start-learning 等 skill](https://x.com/bkdgiffug/status/2123970151477547216) , 即可生成个人学习计划 LEARNING.md.
适合想从原理到实践, 系统补齐 AI 工程能力的开发者.  |
| [500 artificial intelligence project list with code](https://github.com/ashishpatel26/500-AI-Machine-learning-Deep-learning-Computer-vision-NLP-Projects-with-code) | 把 500 多个 AI/机器学习项目全部汇总到了一起, 最关键的是: 全部附带源码. 无论你是想丰富简历, 还是单纯想通过实战进阶, 这一个仓库就够了: ① 覆盖面极广: 从时间序列预测、情感分析, 到目标检测、生成对抗网络(GAN), 几乎涵盖了所有主流方向; ② 实战导向: 每一个项目都不是空谈理论, 是直接给代码, 上手就能跑. ③ 新手友好: 包含了 30 个 Python 实战练习和大量的深度学习入门案例; ④ 进阶必备: 还有专门针对生产环境的 ML 系统构建指南, 含金量非常高. |
| [图解大模型算法](https://github.com/changyeyu/LLM-RL-Visualized) | 🌟100+ 原创 LLM / RL 原理图📚, 《大模型算法》作者巨献！ |
| [人工智能基础设施工程师——学习路径](https://github.com/ai-infra-curriculum/ai-infra-engineer-learning) | 该仓库包含了成为人工智能基础设施工程师的完整 、生产准备学习路径. 通过全面的模块、真实项目以及带有教育性待办事项注释的生产级代码小作品, 你将培养大规模构建、部署和维护机器学习基础设施所需的技能. |
| [机器学习/人工智能面试准备——完整指南](https://github.com/girijesh-ai/ai-interview-codex) | 一套全面的机器学习和人工智能面试准备材料, 涵盖机器学习编码、系统设计、大型语言模型/生成式人工智能和数据结构分析. |
| [AmberLJC/LLMSys-PaperList](https://github.com/AmberLJC/LLMSys-PaperList) | 一份精选的大型语言模型系统相关学术论文、文章、教程、幻灯片和项目列表. |
| [Hands-On Large Language Models](https://github.com/HandsOnLLM/Hands-On-Large-Language-Models) | 此外还有中文版本 [Hands-On Large Language Models CN(ZH) -- 动手学大模型](https://github.com/bbruceyuan/Hands-On-Large-Language-Models-CN). |
| [Train LLM From Scratch](https://github.com/FareedKhan-dev/train-llm-from-scratch) | [Master Full-Stack AI Engineering From First Principles to Production](https://dailydoseofds.github.io/ai-engg-book) 想学大语言模型的底层原理, 网上的教程要么纯讲理论, 要么直接丢个开源模型让你微调, 真正从零手写训练的实战教程太少了. 偶然找到 train-llm-from-scratch 这个项目, 手把手教你用 PyTorch 从零实现一个 Transformer 模型, 在单张显卡上就能完成训练. 从注意力机制、多层感知机到完整的 Transformer 架构, 每个模块都有详细的代码和原理图解, 跟着做就能训出一个能说人话的语言模型. 训练数据用的是 Pile 开源数据集, 涵盖书籍、论文、代码等多种来源. 如果你想搞懂大模型是怎么工作的, 而不只是停留在调用接口的阶段, 这份教程值得跟着动手练一遍. |
| [Resources to learn AI](https://github.com/ArturoNereu/AI-Study-Group) | 学习人工智能的资源. |
| [AI/ML Bookshelf](https://github.com/AniruddhaChattopadhyay/Books) | 13 本免费 AI 书籍.包括 LLM 基础、强化学习、深度学习面试、机器学习数学、OpenAI Agent指南、纸笔机器学习、微调大语言模型、多 Agent 强化学习、ML 系统工程. |
| [girijesh-ai/ai-interview-codex](https://github.com/girijesh-ai/ai-interview-codex) | ML/AI 面试综合技能库, 包含迭代系统设计、生产就绪代码和2026标准. 涵盖 LLM/GenAI、RAG 系统、Agentic AI 和算法从零实现. 包含 LLM 基础知识(推理优化等)、MCP 面试准备指南、系统设计、算法和实战代码示例. |
| [21 Lessons teaching everything you need to know to start building Generative AI applications](https://microsoft.github.io/generative-ai-for-beginners) | 微软的 《Generative AI for Beginners: 面向初学者的生成式人工智能课程》 |
| [AI Infrastructure Engineer - Learning Path](https://github.com/ai-infra-curriculum/ai-infra-engineer-learning) | 通过实践项目和实践学习, 掌握人工智能基础设施工程 |
| [强化学习的数学基础](https://github.com/MathFoundationRL/Book-Mathematical-Foundation-of-Reinforcement-Learning) | 开源书《强化学习的数学基础》 给你画出一条清清楚楚的路线: 从数学入手, 把 RL 的核心逻辑掰开揉碎了喂给你. 全书从头到尾就用一个经典的"网格世界"案例做示范, 每个算法的推导都一步步拆开来讲, 不跳步、不绕弯子. 数学深度的分寸拿捏得特别到位——该严格的地方绝不糊弄, 该简化的地方也不硬撑, 目标就是让你真正吃透每个知识点. |
| [AI 通识课 · AI Essentials](https://github.com/buynao/aipath) | [为中文学习者设计的 AI 入门课](https://aipath.buynao.com)
用可视化和交互演示, 把 AI 的核心原理装进你的直觉 —— 从"神经网络是什么"到亲手搭出 AI 应用, 每课 20 分钟. |
| [Learn AI/ML Interactively](http://github.com/genieincodebottle/generative-ai) | 想系统学习生成式 AI, 网上找到资料过于零散, 或者只讲理论没有实战, 学习效率很低. 在寻找的众多资料中, generative-ai 脱颖而出, 提供了一份全景式的 AI 学习与实战指南. 涵盖大语言模型基础、向量嵌入、提示词工程等核心概念, 每个知识点都配有文档和代码. 收录了 20 多个项目案例, 包括多种高级检索增强生成(RAG)模式、多智能体系统搭建、自然语言转 SQL 查询、情感分析等, 都能直接跑起来. 还整理了 AWS、Azure、Google Cloud 三大云平台的部署指南, 以及面试题库和职业路径建议. |
| [LLM Notes](https://github.com/Fyrgo8/llm-notes) | 大模型学习笔记仓库, 涵盖八股面试、Agent 工程、RL 训练、算法方向选择等主题. |
| [Build a Large Language Model (From Scratch)](https://github.com/rasbt/LLMs-from-scratch) | 想真正把 LLM 从零手写到能预训练 + 微调?  Stanford CS336《Language Modeling from Scratch》建立理论框架和 muscle memory, 今天补上这个工程实现神器——《Build a Large Language Model (From Scratch)》官方配套代码仓库. 两者结合, 基本能把 LLM 底层吃透. |
| [Introduction to Statistical Learning with Python - Study Journey](https://github.com/0xHadyy/isl-python) | 作者阅读 《An Introduction to Statistical Learning》这本经典统计学习入门书的学习过程笔记. 按章节把 ISL 和补充的 ESL 内容用 Python 实现出来. 涵盖回归、分类、重抽样、正则化、非线性模型等章节, 每章都配着对应代码实现和笔记, 还标了完成日期. 仓库里还整理了原书 PDF 链接和补充的机器学习数学推导资料, 方便对照着学. 适合正在看这本书、想找个进度参照或代码实现例子的朋友, 跟着一起学习. |
| [Intelligence for Beginners - A Curriculum](https://github.com/microsoft/AI-For-Beginners) | 一份 AI 入门课程, 12 周 24 课, 从符号主义讲到神经网络、CNN、RNN、GAN, 甚至还有遗传算法和多智能体系统. 之前一直觉得 AI 太庞杂不知道该从哪块切入, 结果这份课程把整个知识树按照"理解-动手-伦理"串起来了, 每个 lesson 都配了 PyTorch 和 TensorFlow 双版本 notebook, 还有 lab 和 quiz. 最惊喜的是连“经典 AI”那部分也没跳过, 知识表示和专家系统直接给了可运行的笔记本. 对于想系统补全 AI 知但怕碎片化的人来说, 等于拿到了一个经过精心编排的完整地图. |
| [《Agentic AI 漫游指南》 ](https://arxiv.org/pdf/2606.24937) | 虽然也有基础知识, 但作者明显没有把主要篇幅放在那些已经被反复讲过的概念上, 而是一路讲到强化学习 RL、推理 Reasoning、评测 Evaluation, 最后才进入 Agentic AI. 所以它更像一本帮你理解 AI 工作机制的书, 而不是一本教你「怎么用 AI 工具」的操作手册. 如果你已经不满足于只会用 ChatGPT、Claude、Cursor, 想进一步理解 AI 为什么能推理、怎么被训练、如何被评测, 以及 Agent 到底是怎么跑起来的, 这本书挺值得收藏. |
| [Advanced NLP Spring 2026 Code](https://github.com/cmu-l3/anlp-spring2026-code) | CMU 这门 NLP 课最硬核的地方: 第一份作业就让你从零手搓一个 LLaMA. 卡内基梅隆大学公开了 [2026 春季《Advanced NLP》课程](https://cmu-l3.github.io/anlp-spring2026), 教授是 Sean Welleck. 整套资源包括完整课程主页、课件、视频和配套代码, 内容从 Tokenizer、Transformer、语言模型基础, 一路讲到 RAG、多模态、RLHF、MoE、长上下文和 test-time scaling. 这门课最有价值的地方, 不仅是教你怎么调用大模型 API, 而且把大模型能力背后的工程路径也拆开给你看. 从「Build Your Own LLaMA」这种手搓模型作业, 到后面的推理、效率、评测和 Agent, 它训练的其实是一种更底层的能力: 你能不能理解模型为什么能工作, 为什么会变强, 为什么有时会失败. 这也很符合现在 AI 的技术拐点. 过去大家更关心参数规模, 谁的模型更大; 现在越来越多关键进展, 开始发生在推理侧、效率侧和系统侧: 怎么让模型更会思考, 怎么调度专家, 怎么检索外部知识, 怎么在有限算力下获得更好的输出. 所以这门课不只是 NLP 进阶课, 更像一份 2026 年大模型研究者的训练路线图. AI 时代真正的分水岭, 可能不只是会不会使用模型. [YouTube-CMU Advanced NLP Spring 2026](https://www.youtube.com/playlist?list=PLqC25OT8ZpD15emhQhNjRLym77-sp2kAx) |
| [大模型基础](https://github.com/ZJU-LLMs/Foundations-of-LLMs) | 分享一本通俗好读的开源书《大模型基础》. 从大语言模型入门到架构演化, 再到 Prompt 工程、参数高效微调、模型编辑、检索增强生成(RAG)等关键技术, 一本串起来. 全书 6 章, 每章以一种动物为线索, 配合案例讲透核心方法, 读起来更直观、更容易上手. |
| [Unpacking ChatGPT(拆开 GPT)](https://github.com/aa1143/unpacking-chatgpt) | 本仓库统一管理系列的公众号文章、视频脚本、白板与分镜、封面、社交平台文案、参考资料和发布记录. 用后端工程师的视角, 把 ChatGPT 从模型原理到工程应用讲明白. 《拆开 GPT》是一套面向非专业读者的中文科普系列. 每一期从一个具体问题出发, 只解释一个核心概念, 并把模型原理连接到真实的产品现象和工程实践.<br>1. 第一阶段: ChatGPT 怎么回答问题——Token、Embedding、位置、Attention、Transformer、生成.<br>2. 第二阶段: ChatGPT 怎么获得能力——预训练、损失函数、反向传播、指令微调、RLHF、DPO.<br>3. 第三阶段: ChatGPT 如何成为产品——幻觉、上下文、RAG、工具调用、Agent、AI 编程. |
| [2024/10/19, Rohit Patel, Understanding LLMs from Scratch Using Middle School Math](https://towardsdatascience.com/understanding-llms-from-scratch-using-middle-school-math-e602d27ec876/) | 本文来自于Rohit Patel, 作者是Meta 数据科学总监兼 GenAI. 用尽可能简单的描述, 解释了LLMs的构建和工作原理. 经典长文, 内部有很多译文. 推荐阅读 [2026/05/04, 微信公众号--AI大模型应用实践, 中学生就能看懂: 从零开始理解LLM内部原理【十四, 大结局】｜理解 Transformer 架构](https://mp.weixin.qq.com/s/ixtL65L50QPmtaxRQ57drA), [2024/12/20, 微信公众号--数据派THU, 独家 | 用初中数学从零开始理解大语言模型(下)](https://mp.weixin.qq.com/s/Jf9TkeXgc5JpVelmvvNZTg), [2025/01/08, 微信公众号--丁师兄大模型, LLM工作原理, 很直观很好懂!](https://mp.weixin.qq.com/s/iIZF58iFHXqU15n8_4nEOg)<br>其他类似的还有很多,  [2024/11/30, 微信公众号--中国指挥与控制学会, CICC科普栏目｜用初中数学理解LLM工作原理](https://mp.weixin.qq.com/s/8BkNM2F0SYDJ4HPyk-ulHA), [2025/03/20, 微信公众号--数科纵横, 《使用中学数学从头开始理解LLM》](https://mp.weixin.qq.com/s/HjgOPRkbVFVBHJ4YKHzB9A), [2025/01/05, 微信公众号--林锵锵, 使用初中数学从零开始理解 LLMs](https://mp.weixin.qq.com/s/OEfhumiSYgLP5Tlmni-Rfw), [2025/09/05, 微信公众号--Ai学习的老章, 用初中数学从零理解大模型](https://mp.weixin.qq.com/s/PMJX7w_4-EPAjPUo9h0wHQ), [2024/11/30, 微信公众号--数学中国, 用初中数学理解LLM工作原理](https://mp.weixin.qq.com/s/vofXHc5UsM2izj_J9CJ16g). |
| [2026/07/02, 「用初中数学讲明白AI」连载系列](https://mp.weixin.qq.com/s/p5pKX9HRQATs8cpQXG_xEg) | 微信公众号--AI Native 启示录的连载博文, 从另外一个维度讲解 LLM 的原理, 其他类似文章 [2025/11/12, 微信公众号--林间有风, 白话Transformer(上](https://mp.weixin.qq.com/s/vqvr-1YVn9mIW2ZOdvfTDQ), [2026/01/08, 微信公众号--戴戴向前冲, 如何只用初中数学讲清楚大语言的原理](https://mp.weixin.qq.com/s/o30u71WGGgLvVIOvs-9hIw), [2024/01/01, 微信公众号--AINLPer, 揭秘 Transformer 的数学原理](https://mp.weixin.qq.com/s/qVZqwpD7ngdSX-UzIj68hw), [2025/09/24, 微信公众号--IRR 实验室, 如何用中学知识理解大模型技术原理](https://mp.weixin.qq.com/s/QyotH4Fw3Ybl72-eGSBnfA) |
| [Tech with Mak @techNmak, Understanding_Attention_Handbook](https://drive.google.com/file/d/1fCHQ5xCQJ6jZszAYf-qP3VIySbzFIEDv/view)<br>[理解注意力](https://drive.google.com/file/d/1vmngmpSAJJg408Hy9NjwLiKPhWUpz4VZ/view) | [Tech with Mak, 我整理了一本关于注意力机制如何运作的手册, 从 Q/K/V 方程一直到它在现代大语言模型中实际的运行方式. 自注意力与交叉注意力, 因果掩码, 多头注意力, RoPE, KV 缓存, MHA/MQA/GQA/MLA, FlashAttention, 手动推导, 附有对原始论文的引用. (https://x.com/techNmak/status/2096004794192404728), [轩辕之风, @xuanyuanzhifeng, 《理解注意力》的中文版, 我用GPT-6-Astra翻译了, 分享地址在这里. ](https://x.com/xuanyuanzhifeng/status/2096772376856084824)<>[https://drive.google.com/file/d/13PucjYSadngh5kPAzSN5PlWIf9nkdN_A/view](https://drive.google.com/file/d/13PucjYSadngh5kPAzSN5PlWIf9nkdN_A/view)<br>[Understanding RoPE](https://drive.google.com/file/d/1wk-zbPrnYqqViex4MklXLtbiaeWItI-I/view)<br>[RAG & Context Engineering](https://drive.google.com/file/d/1-hwxsU1U0ghO4938kcTdnRQwl5CCtB6L/view)<br>[Embeddings, Vector Search & Retrieval](https://drive.google.com/file/d/1Us2AKJAfkqKusKBg6sA1-CFEg3PIUxg3/view)<br>[Training & Post-Training LLMs](https://drive.google.com/file/d/1svj2ff2KiR_DZ1lZPI7_W-tSlZGJLvMx/view)<br>[LLM Inference and Serving Interview_Questions 30Q](https://drive.google.com/file/d/1b74KeMblGt8wkbFEMW-HE1uFw90urYaY/view)<br>[Transformers & Model Architecture Interview Questions](https://drive.google.com/file/d/1xcI_FzVWw3FT1u8vNtcAlhvFSqlSeYYw/view)<br>[LLM Foundations 25 Interview Questions](https://drive.google.com/file/d/1a10mmWsvBsds77AUTAnXKDqqGqrIrYv2/view)<br>[Top 50 Large Language Model (LLM) Interview Questions](https://drive.google.com/file/d/1cUxKspEXgQ64s4OFEw0kabf_qNauOPiH/view)<br>[Understanding KV Cache](https://drive.google.com/file/d/12KlRm0YLYrfpLF2q3_tBDNMMkJ7_bYNF/view), [理解 KV 缓存](https://drive.google.com/file/d/1NLWUo0L7pJ4Ui9G4_-tKaWnIgwyfbvsq/view) |
| [Transformer 全景图](https://www.xuanyuancode.com/ai-llm/lessons/appendix-transformer-3d) | [轩辕之风 @xuanyuanzhifeng, Transformer那期视频在Youtube播放12W+了, 在X也帮助我粉丝破千了. 为了帮助大家有一个更整体全局的视野理解Transformer, 我做了一个Transformer全景图动画. 可以很直观的看到一个Token是怎么一步步进行词嵌入、位置编码、QKV生成、注意力计算、多头注意力、FFN提取特征、多层BLOCK堆叠、最后算出下一个token的](https://x.com/xuanyuanzhifeng/status/2097159597127847950) |
| [2026/09/09, 南晚Nanwan @snwiki238337, 把Transformer底裤扒光, 从Transformer到大模型](https://x.com/snwiki238337/status/2097583827661296023) |
| [2026/09/10, 小互-AI解读站, 爱丁堡大学发布 20 页免费论文: 教你用最简单的方法看懂 ChatGPT 背后的数学](https://best.xiaohu.ai/article/math-of-llms) |
| [2026/09/07, How did we go from GPT-2 to Kimi3?](https://programmerftw.github.io/llm-breakdown-/)
| [2026/09/16, DeepSeek v4.1 Flash 架构分析](https://www.k-a.in/deepseek-v4-1-flash.html), [DeepSelect: 把 TopK 推向内存带宽的天花板](https://talks.superalign.cn/deepselect/), [2026/09/13, Wei @wei_wang, 有人把 DeepSeek V4.1 Flash 的 Causal Encoder-Decoder 思路, 移植到了现有的 Qwen3-8B 上. ](https://x.com/wei_wang/status/2098962121715302542), [用 3D 演示的方式对比 Transformer 和 DeepSeel v4.1 Flash](https://github.com/petergpt/transformer-architecture), [You Only Cache Once: Decoder-Decoder Architectures for Language Models](https://arxiv.org/abs/2405.05254) |
| [鱼皮的 AI 知识库](https://github.com/liyupi/ai-guide) | 完全免费开放的 AI 知识共享平台 | 减少信息差, 让每个人都能享受技术红利 |
| [《AI Infra 大话西游之水滴石穿》——从基础设施到智能未来的工程哲学与实战指南](https://github.com/lilinji/ai-infra-odyssey) | 本专栏历时沉淀, 构建了从底层物理硅基、编译算子到万卡超算调度中枢的完整 8 层工业级技术栈. |
| [2026/05/22, LLMs 101: A Practical Guide (2026 Edition)](https://x.com/TheAhmadOsman/status/2057590224729911346) |
| [NVIDIA Model Optimizer](https://github.com/NVIDIA/Model-Optimizer)
| [Resources for AI engineers](https://github.com/chiphuyen/aie-book) | Chip Huyen 的 AI 工程伴侣仓库. 基础模型的普及使人工智能从一门专业学科转变为人人可用的强大开发工具. 本书涵盖了将基础模型从端到端调整以解决现实问题的过程, 涵盖了其他工程领域的经典技术以及基础模型中出现的技术. |
| [Build A Reasoning Model (From Scratch)](https://github.com/rasbt/reasoning-from-scratch) | 从零开始构建推理模型, 视频合集 [Building Reasoning Models from the Ground Up: A Full Video Course](https://magazine.sebastianraschka.com/p/building-reasoning-models) |
| [大模型学习路线图](https://nano-ai.tech) | [纳米 AI](https://x.com/antiAIvo) 搭建的 Transformer/agent 的理解和学习的网站, [2026/09/04, 纳米 AI, 以"我 跑"→"I run"为例,完整流程是这样的:](https://x.com/antiAIvo/status/2095740082032636215), [2026/09/04, 用"猫吃鱼"这个例子, 理解Transformer-Attention: 注意力机制](https://x.com/antiAIvo/status/2095840337831121183), 注意这里更好理解, [但是有一些错误的认识](https://x.com/gatieme1024/status/2096167289154593084), [通过 GPT2 来学习 Transformer 的注意力机制, 有一些新的感悟, 感觉理解了"注意力"背后的设计思路](https://x.com/antiAIvo/status/2096079171000979581) |
| [AI Coding Dictionary](https://www.aicodingdictionary.com/) | Matt Pocock 做的的一个网站 AI Coding Dictionary. 用大白话解释 AI coding 术语的词典, 并且做成了可交互的关系图. AI coding 领域现在术语爆炸 很多词被用得模糊 好多营销话术 这个站点把核心概念拆成短小和非常准确的解释 而且这些词还是非常新的 里面好多词我都没有听说过. 比如我视频中搜索的 software factory / dark factory / 以及 AFK (away from keyboard).  都非常长知识 |
| [LLM Learning](https://jonathanding.github.io/llm-learning/zh) | [jonathanding/llm-learning](https://github.com/jonathanding/llm-learning), 基于 Astro + MDX + React 构建的 LLM 技术知识库网站, 以交互式可视化的方式讲解大语言模型核心概念. 本项目的所有内容(文章、交互组件、可视化)均由 AI 生成. |
| [Jason2Brownlee/awesome-llm-books](https://github.com/Jason2Brownlee/awesome-llm-books) | Awesome LLM Books 做了份精选书单, 不是把书简单堆一块儿——每本都要过六道筛选才进榜. 目前收了 24 本, 入门原理、模型构建与训练、应用开发、Prompt 工程、部署这些方向都能找到对口的. 每本还标了作者、出版社、评分和阅读链接, 挑书前先扫一眼就行. |
| [skyzh/tiny-llm](https://github.com/skyzh/tiny-llm) | 一个开源课程, 用于围绕 Qwen3 构建一个小型 vLLM 风格的推理引擎. |
| [NVIDIA/Model-Optimizer](https://github.com/NVIDIA/Model-Optimizer) | 一个统一的库, 包含了最先进的模型优化技术, 如量化、蒸馏、剪枝、神经架构搜索、推测解码等. |
| [inference-engineering](https://www.baseten.co/inference-engineering) | 这是绝对最佳的机器学习入门博客. 训练教会模型它所知道的一切. 推理是指之后发生的一切, 每次有人使用它时, 账单才是真正落在这儿的地方. 要好好服务生成模型, 意味着要跨越技术栈的奇特范围工作: 一端是注意力核心, 另一端是跨三端云端的 GPU 采购.  [learn-inference](https://learn-inference.com) 是 Philip Kiely 的《Inference Engineering》 的互动指南. 它遵循原著的结构, 涵盖同样的主题. 我重写了解释, 并为那些你通过转动旋钮比读一段落更快掌握的部分搭建了模拟器. |
| [All the Transformer Math You Need to Know](https://jax-ml.github.io/scaling-book/transformers) | 扩展模型所需的所有 Transformer 数学知识, 浓缩在一章中: ① 矩阵乘法占主导地位. 计算量随 N³ 增长, 但内存流量仅随 N² 增长, 因此更大的矩阵乘法更容易饱和; ② 训练 ≈ 6 × 参数 × 标记 FLOPs: 2 次前向 + 4 次后向, 因此是推理的 3 倍; ③ 注意力机制仅在序列长度 > 8× d_model 时才会超过 MLP. 在 d=8K 时约为 64K 标记; 较小的模型会更早达到这一阈值; ④ 完整激活检查点技术可将 6× 提升至约 8×; ⑤ KV 缓存 ≈ 2·S·L·K·H 每个序列, 这就是 GQA 存在的原因. 还涵盖了 MoE 以及 FlashAttention 如何规避二次内存开销.  |
| [](https://skyzh.github.io/tiny-llm/) |
| [](https://github.com/datawhalechina/zero-to-sglang/blob/main/README_zh.md) |
| [](https://github.com/zhuangzhaoyeye/llm_course) | 写给算法工程师的大模型课程: 34 课, 每课从一个问题出发, 用具体数字把机制从头算一遍 |
| [](https://github.com/TensorTonic/llm-optimization-handbook) | 想在 AI 推理领域工作? 从这里开始. 48 个主题, 涵盖量化、KV 缓存、GPU 内核、批处理与服务, 附带动手编码问题. 前 3 个阶段涵盖了大多数面试问题.  |
| [从 Transformer 的矩阵流转到现代优化器推导(SGD → AdamW → Muon)](https://mizore.blog/posts/from-transformer-matrices-to-muon) | [2026/11/26, 雨夹雪❄️ @mizorewww, 最近在学习llm的基础,我写了一篇博客,里面有各种我自己的学习上的问题和解释,大家可以看一下,参考一下我的困惑](https://x.com/mizorewww/status/2125480111332061423) |
| [](https://github.com/patchy631/time-to-first-token) | 想在 LLM 推理上死磕到底的, 这份东西得当成硬骨头啃. 一位老哥张罗出一本 LLM 工程师实战手册, 名叫 time-to-first-token, 每天挤出半小时, 磨上 10 周, 凑齐 50 堂课. 一路从头垒起, 直到搭出整套能在生产环境跑的栈: 1️⃣ 先建认知模型, 吃透 Decode 为什么撑爆显存、Prefill 为什么吃满算力; 2️⃣ 硬啃 vLLM 源码, PagedAttention 和调度器核心逻辑一个不跳; 3️⃣ 上 Prometheus、Grafana, 把 TTFT 和队列状态盯死; 4️⃣ 直接怼 1000+ 并发压测, FP8、INT4 量化怎么取舍讲得明明白白. |
| [](https://cme295.stanford.edu/cheatsheet) | 斯坦福的 LLM/Transformers 速查表, 把现代 AI 的大部分内容浓缩到了短短 6 页里. 这是其中一页的示例. 非常适合用来确保你掌握了所有基础知识, 把它当作机器学习的学习路线图 |
| [](https://github.com/samir-sarwar/samir-vllm) |
| [](https://huggingface.co/learn/llm-course) |
| [cme295.stanford](https://cme295.stanford.edu/cheatsheet/) | [斯坦福大学 CME 295 课程: Transformer 与大语言模型速查表](https://github.com/afshinea/stanford-cme-295-transformers-large-language-models/tree/main/zh)
| [2026/11/28, BURKOV @burkov, 我推荐这些书来弥补这次可耻的焚书企图](https://x.com/burkov/status/2126397634994712837). [《百页机器学习书》](https://themlbook.com), [《百页语言模型书》](https://thelmbook.com), [《百页深度强化学习书》](https://thedrlbook.com) |
| [](https://avidlive.ai/llm-math) | 大语言模型背后的整套数学原理 |
| [](https://udlbook.github.io/udlbook/) | 麻省理工这本爆火的深度学习教材, 完整免费中文版居然也有了——《深入理解深度学习》从基础一路讲到神经网络、CNN、Transformer、扩散模型、强化学习等核心内容, 每章还配了 PPT + Python 练习代码, 系统自学再合适不过. 重点是: 原版免费公开, 中文版也有人完整翻译整理好了. [Deep Learning 中文翻译](https://github.com/exacity/deeplearningbook-chinese) |
| [UNDERSTANDING TRANSFORMERS AND ATTENTION MECHANISMS: AN INTRODUCTION FOR APPLIED MATHEMATICIANS](https://arxiv.org/pdf/2604.00965) |  《理解 Transformer》是一篇 13 页的介绍, 讲解现代语言模型背后的数学原理. 我会推荐给任何刚接触这个领域的人. 它解释了文本如何变成向量, 以及 Transformer 如何将各个注意力头的输出结合起来, 为每个词元生成一个上下文感知的表示. [参考](https://github.com/Coder-World04/ML-AI-Research-Papers---Solved)
| [](https://smlbook.org/book/sml-book-draft-latest.pdf) | 面向科学家和工程师的机器学习 |
| [codecrafters-io/build-your-own-x](https://github.com/codecrafters-io/build-your-own-x#build-your-own-ai-model) | [2026/12/02, 旺旺 @TiagerBao, Build Your Own X, 覆盖30多类技术的实战教程合集: 大语言模型、RAG、AI Agent Redis、数据库、搜索引擎; Docker、Git、操作系统; 浏览器、编程语言、游戏引擎; 涵盖 Python、Go、Rust、C++ 等语言, 提供分步骤实现教程. ](https://x.com/TiagerBao/status/2128051199282966552) |
| [An Introduction to Transformers](https://arxiv.org/abs/2304.10557) | Transformer 入门. |
| [](https://fanout.sh/inference-eng) | [Eason Huang @GuyOnWifi, 我从零开始构建了一个 LLM 推理引擎, 以了解 @vllm_project 和 @sgl_project 中的速度实际上来自哪里. ](https://x.com/notsurajgaud/status/2128399452004397359)
| [](https://blog.pgmesa.com/series/rebuilding-pytorch/) | 这是一组非常棒的文章, 作者逐一拆解了 torch 底层的各项机制——张量、算子、梯度、内核, 以及 CPU 和 GPU 之间的差异等|
| [](https://aiatlas.codefirsttech.ai) |
| [](https://github.com/amitshekhariitbhu/transformers-explained) | Transformer 架构逐步解释——完整架构、每一种注意力变体、位置嵌入以及 Transformer 内部的每一层.  |
| [](https://github.com/owlman/CS_StudyNotes/blob/master/02_%E5%9F%BA%E7%A1%80%E7%90%86%E8%AE%BA%E5%AD%A6%E4%B9%A0/%E4%BA%BA%E5%B7%A5%E6%99%BA%E8%83%BD/01.%E5%AD%A6%E4%B9%A0%E7%AC%94%E8%AE%B0/Transformer%20%E6%9E%B6%E6%9E%84%E8%AF%A6%E8%A7%A3.md) | Transformer 架构详解 |
| [](https://github.com/aporiafox/AI-Xue) | 《AI学》开源实验教科书, 一套开源的中文高中人工智能通识教材: 上、下两册共 178 页, 附带 Typst 源码、300 DPI 高清 PDF 和互动实验网页. 它是个人编写的“通识实验本”, 不是教育部门审定的教科书. 上册(97 页): 讲"AI 现在是什么样", 用漫画和故事切入, 覆盖 Transformer 与模型生态、文风调优、混合专家与深度思考、长上下文、开放权重、多模态、智能体权限、幻觉与著作权. AI 为什么爱夸人、奖励投机这类实用话题也在这一册; 下册(81 页): 讲“AI 为什么有这些边界”, 只用高中向量、概率和不等式, 推出 20 条小定理. 比如无核验的多数投票在单个模型准确率低于 50% 时越投越错. 全书共 89 幅编号图表, 其中有 31 张单独拆分的高清原理图, 另有一张把主流模型画进《最后的晚餐》的长卷. [《AI学》: 高中生也能算懂的人工智能通识教科书](https://aporiafox.github.io/AI-Xue) |
| [动手学](hands-on-learning-one.vercel.app) | 把抽象的知识拆成能亲手操作的小实验: 拖滑块、点按钮, 结果马上变化. 选一个系列开始. 作者看了 Dario 的访谈说未来人们应该如何使用AI. 有人顺手整理了一份相关的学习清单: Anthropic 的提示工程教程和官方课、微软的生成式 AI 和智能体入门、Hugging Face 智能体课、OpenAI 和 Claude 的 Cookbook, 一直到 Karpathy 的神经网络从零到精通. [2026/12/12, Mike🚦 @mikelee205, Mike 把 Dario 访谈中提到的 AI 学习清单做成了免费动手课程「跟 D XxXx 一起学 AI」](https://x.com/mikelee205/status/2131497392361079294): 每 10 分钟一个知识点, 边动手边看效果, 一小时理清一个知识框架. 他的理念是搭好框架后在实际做事中细化, 而不是先啃三个月理论.  |
| [Byhand.AI](https://pro.byhand.ai) | [Tom Yeh @ProfTomYeh](https://x.com/ProfTomYeh) 的 ByHand 系列<br>[2026/12/10, 使用这个工作流, 切换适配器权重, 让 Qwen 或 Gemma 这类模型表现出不同的行为, 比如大量使用表情符号 🐶🎉😄、像 Tom Yeh 教授一样说话(每句话都加上“by hand”)、列出一串答案, 或者画脸 :=) 👉 ](https://pro.byhand.ai/workflow/adapter)<br>[2026/12/12, 在本地、在浏览器中运行原始 Transformer 👉](http://byhand.ai/translate)<br>[2026/12/06, Qwen4 ~ 使用 ByHand 图解打开黑箱👉](https://byhand.ai/qwen4)<br>[2026/12/02, 亲手打造 Transformer  打开黑箱](https://byhand.ai/transformer)<br> |
| [Learn AI Layer by Layer](https://learnai.robennals.org/) | 了一个很有意思的网站, 可以学习 AI 的运作机制. 有15章和80个交互式工具, 你可以通过调整参数, 观察神经网络、嵌入、注意力机制和 Transformer 的行为. |
| [](https://github.com/duoan/TorchCode) | TorchCode 是一个「PyTorch 版 LeetCode」: 把 ML 面试高频的手写算子 / 手搭模块做成可自动判分的刷题环境, 基于 Jupyter, 自托管或在线直接跑, 不用 GPU、不用注册、不用上云. 它解决什么痛点. Meta、DeepMind、OpenAI 这类团队的 ML 岗, 常要求候选人白板/手写 softmax、LayerNorm、MultiHeadAttention、Transformer Block, 光读论文不够, 得能裸写张量代码. TorchCode 把这件事变成结构化练习: 写完后本地 check(...) 立刻判分 |
| [](https://www.tensortonic.com) | TensorTonic(tensortonic.com)是一个机器学习编码练习平台, 核心理念是“别再看教程了, 直接动手把算法从零实现一遍”. 它把 ML 算法、GPU 内核、论文复现、数学推导和交互可视化整合在同一个浏览器 IDE 里, 代码提交后立刻跑测试反馈, 定位是“完整的 ML 工程实践平台”. |




### 5.1.3 论文理论汇总
-------

| 项目 | 描述 |
|:---:|:---:|
| [Hannibal046/Awesome-LLM](https://github.com/Hannibal046/Awesome-LLM) | 一份关于大型语言模型的精选论文列表, 尤其是与 ChatGPT 相关的论文. 它还包含用于 LLM 培训的框架、要部署 LLM 的工具、有关所有公开可用的 LLM 检查点和 API 的 LLM 课程和教程. 其他类似的 [WangRongsheng/awesome-LLM-resources](https://github.com/WangRongsheng/awesome-LLM-resources), [AiHubCN/Awesome-Chinese-LLM](https://github.com/AiHubCN/Awesome-Chinese-LLM) |
| [dair-ai/ML-Papers-of-the-Week](https://github.com/dair-ai/ML-Papers-of-the-Week) | 每周 AI 热点论文. |
| [Lightning-AI/litgpt](https://github.com/Lightning-AI/litgpt) | LitGPT 是一个强大的工具, 使开发人员能够利用 LLM 的最新进展. 其全面的功能、用户友好性以及不断发展的社区使其成为构建和部署 LLM 应用程序的理想选择. |
| [aishwaryanr/awesome-generative-ai-guide](https://github.com/aishwaryanr/awesome-generative-ai-guide) | 关于人工智能的开源综合站点, 汇总了相关的论文以及课程, 以及业界前沿资讯. |
| [LuckyyySTA/Awesome-LLM-hallucination](https://github.com/LuckyyySTA/Awesome-LLM-hallucination) | 这项研究调查了与大型语言模型幻觉相关的论文. 包括相关的调查或分析论文、幻觉原因、幻觉检测和基准、幻觉缓解, 以及该领域的挑战和开放性问题. |
| [Datawhale](https://github.com/datawhalechina) | Datawhale 是一个专注于数据科学与 AI 领域的开源组织, 汇集了众多领域院校和知名企业的优秀学习者, 聚合了一群有开源精神和探索精神的团队成员. Datawhale 以 "for the learner, 和学习者一起成长" 为愿景, 鼓励真实地展现自我、开放包容、互信互助、敢于试错和勇于担当. 同时 Datawhale 用开源的理念去探索开源内容、开源学习和开源方案, 赋能人才培养, 助力人才成长, 建立 起人与人, 人与知识, 人与企业和人与未来的联结. |
| [zjunlp/LLMAgentPapers](https://github.com/zjunlp/LLMAgentPapers) | 关于大型语言模型代理的必读论文. |
| [mli/paper-reading](https://github.com/mli/paper-reading) | 深度学习论文精读. |
| [AmadeusChan/Awesome-LLM-System-Papers](https://github.com/AmadeusChan/Awesome-LLM-System-Papers) | 收集了大语言模型系统论文, 涵盖了算法 - 系统协同设计, 推理系统相关的内容. |
| [tensorchord/Awesome-LLMOps](https://github.com/tensorchord/Awesome-LLMOps) | 精选了 LLMOps 工具, 收集和整理了大量优秀的 LLMOps 工具, 涵盖了模型, 服务, 安全, 可观测性等多个领域. |



## 5.2 Survey
-------


[AIWIKI.AI, the AI and ML Wiki](https://aiwiki.ai/wiki/AI_ML_Wiki)

[2025 年 AI 领域最值得关注的博主和一手信息源盘点 - 强化学徒的文章 - 知乎](https://github.com/kaixindelele/2025-Awesome-AI-Bloggers)


| 时间 | 分类 | Survey | 作者 | GitHub | 描述 |
|:---:|:----:|:------:|:---:|:------:|:----:|
| 2024/03/01 | 综述 | [NiuTrans/ABigSurveyOfLLMs](https://github.com/NiuTrans/ABigSurveyOfLLMs) | [NiuTrans](https://github.com/NiuTrans/ABigSurveyOfLLMs) | [NiuTrans](https://github.com/NiuTrans/ABigSurveyOfLLMs) | 一个关于大语言模型的综合性调研集合, 包含 150 多篇关于 LLM 的调研论文. 这些调研涵盖了 LLM 的各个方面, 包含通用调研, Transformer, 对齐, 提示学习, 上下文学习, 推理链, 提示工程, 数据, 评估, 社会问题, 安全性, 幻觉, 属性, 高效 LLM, 学习方法, 多模态 LLM, 基于知识的 LLM, 检索增强型 LLM, 知识编辑, LLM 扩展, LLM 与工具, LLM 与交互, 长序列 LLM, 以及 LLM 在教育, 法律, 医疗, 游戏, NLP 任务, 软件工程, 推荐系统, 图谱等领域的应用. |
| 2024/01/16 | 多模态 | [A Survey of Resource-efficient LLM and Multimodal Foundation Models](https://arxiv.org/abs/2401.08092) | Mengwei Xu | [UbiquitousLearning](https://github.com/UbiquitousLearning/Efficient_Foundation_Model_Survey) | 一篇关于资源高效的大模型和多模态基础模型的综述论文. 论文涵盖了算法和系统两个方面的创新, 包括了高校的模型架构, 训练算法, 推理算法和模型压缩等内容. |
| 2024/04/18 | 效率提升 | [The Efficiency Spectrum of Large Language Models: An Algorithmic Survey](https://arxiv.org/abs/2312.00678) | Tianyu Ding | [tding1](https://github.com/tding1/Efficient-LLM-Survey) | 一篇关于提供大语言模型效率的综合性调查论文, 全面回顾了旨在提高 LLM 效率的算法, 涵盖了扩展定律, 数据利用, 架构创新, 训练和调优策略以及推理计划等. [知乎 - 无影寺 -【LLM / 大模型】大语言模型效率谱: 算法综述(](https://zhuanlan.zhihu.com/p/671376104) |
| 2024/04/22 | 效率提升 | [A Survey on Efficient Inference for Large Language Models](https://arxiv.org/abs/2404.14294) | Zixuan Zhou | NA | 1. [如何加速大模型推理? 万字综述全面解析大语言模型高效推理技术](https://www.sohu.com/a/790365299_121119001)<br>2. [知乎 -- 罗清雨 -- 大语言模型高效推理综述](https://zhuanlan.zhihu.com/p/707685591)<br>3. [LLM 推理加速调研](https://zhuanlan.zhihu.com/p/699776257) |
| 2024/05/23 | 效率提升 | [Efficient Large Language Models: A Survey](https://arxiv.org/abs/2312.03863) | Zhongwei Wan | [AIoT-MLSys-Lab](https://github.com/AIoT-MLSys-Lab/Efficient-LLMs-Survey) | 本文对高效 LLMs 研究的发展进行了系统而全面的回顾, 并将文献整理成由三个主要类别组成的分类法, 从模型中心、数据中心和框架中心的角度涵盖了不同但相互关联的高效 LLMs 主题, 并且从以模型为中心和以数据为中心的角度, 回顾了 LLMs 的算法层面和系统层面的高效技术. 详细介绍了每个分类下的具体技术, 如: 量化, 剪枝, 知识蒸馏, 数据选择, 提示工程等 <br>1. [知乎 -- 黄浴 -- 高效大语言模型: 综述](https://zhuanlan.zhihu.com/p/671710012)<br>2. [知乎 -- 磐石 -- 大模型高效推理 I 推理技术框架总结](https://zhuanlan.zhihu.com/p/696850285)<br>3. [知乎 -- 享享学 AI-- 大模型 LLM 微调技术方法汇总！](https://zhuanlan.zhihu.com/p/673675939)<br>4. [CSDN-rommel rain-Efficient Large Language Models: A Survey](https://blog.csdn.net/qq_52024723/article/details/143415741) |
| 2024/05/17 | 效率提升 <br> 多模态 | [Efficient Multimodal Large Language Models: A Survey](https://arxiv.org/abs/2405.10739), [CSDN - 星夜 Zn-Efficient Multimodal Large Language Models: A Survey (高效多模态大型语言模型综述 - 全文翻译)](https://blog.csdn.net/qq_29868553/article/details/144163118), [知乎 - 吕阿华 -【MLLM 研究综述】《Efficient Multimodal Large Language Models: A Survey》——腾讯最新多模态大模型综述](https://zhuanlan.zhihu.com/p/701495021) |
| 2023/06/23 | 多模态 | [A Survey on Multimodal Large Language Models](https://arxiv.org/abs/2306.13549) | Shukang Yin | [BradyFU](https://github.com/BradyFU/Awesome-Multimodal-Large-Language-Models) | 本综述中主要介绍了多模态幻觉、多模态上下文学习 (Multimodal InContext Learning, M-ICL)、多模态思维链(Multimodal Chain of Thought, M-CoT) 和 LLM 辅助的视觉推理 (LLM-Aided Visual Reasoning, LAVR) 等. |
| 2024/07/26 | 模型压缩 | [Comprehensive Study on Performance Evaluation and Optimization of Model Compression: Bridging Traditional Deep Learning and Large Language Models](https://arxiv.org/abs/2407.15904) | Aayush Saxena | [Comprehensive](https://arxiv.org/abs/2407.15904) | 近年来, 深度学习模型在大多数行业都取得了巨大成功. 这些模型的发展还导致模型大小和能源需求增加, 使其难以在低计算设备上的生产环境中进行部署. 全球互联设备数量的增加保证了压缩模型可以轻松部署在本地设备上, 但计算容量和电源可访问性较低. 不同的研究人员提出了广泛的解决方案来减小此类模型的大小和复杂性, 其中突出的是权重量化、参数修剪、网络修剪、低秩表示、权重共享、神经架构搜索、知识蒸馏等. 在这项研究工作中, 我们调查了使用量化和修剪技术进行压缩的各种训练有素的深度学习模型的性能影响. 我们在图像分类、对象检测、语言模型和基于生成模型的问题陈述中使用的常用深度学习模型上实施了量化和剪枝压缩技术. 我们还探讨了各种大型语言模型在量化和低秩适应后的性能. 我们对所有相关问题陈述使用了标准评估指标(模型的大小、准确性和推理时间), 并通过讨论挑战和未来的工作来总结本文. |
| 2024/06/04 | 投机 | [Unlocking Efficiency in Large Language Model Inference:A Comprehensive Survey of Speculative Decoding](https://arxiv.org/abs/2401.07851) | Heming Xia | [hemingkx/SpeculativeDecodingPapers](https://github.com/hemingkx/SpeculativeDecodingPapers) | [COLING 2025 Tutorial:Speculative Decoding for Efficient LLM Inference](https://speculative-decoding.github.io), [知乎 - LLM 推理加速新范式！推测解码(Speculative Decoding)最新综述](https://zhuanlan.zhihu.com/p/678404136) |
| 2025/06/16 | 离散扩散 (Discrete Diffusion) | [Discrete Diffusion in Large Language and Multimodal Models: A Survey](https://arxiv.org/pdf/2506.13759) | xML 团队 | [LiQiiiii/DLLM-Survey](https://github.com/LiQiiiii/DLLM-Survey) | 本文全面综述了基于离散扩散范式的大语言与多模态模型, 揭示其通过并行解码和去噪策略实现加速推理与精细控制的核心机制, 构建了涵盖理论框架、实现技术与应用场景的完整技术体系. 本文系统梳理了基于离散扩散的大语言模型(dLLMs) 和多模态语言模型 (dMLLMs) 的技术发展脉络. 与传统的自回归模型相比, 这类模型通过并行解码机制和去噪生成策略, 实现了高达 10 倍的推理加速, 同时在细粒度输出控制和动态感知响应方面展现出独特优势. 研究揭示了该领域发展的两大驱动力: 一是自回归模型积累的海量数据和基础设施, 二是吸收状态扩散、转移矩阵优化等数学模型的突破. 论文从历史沿革、数学框架、模型分类三个维度构建技术体系, 特别阐述了全注意力机制与多标记预测的协同优化方法, 以及蛋白质序列生成等跨领域应用的实现路径. 实验分析表明, 当前领先的 d(M)LLMs 在保持同等生成质量的前提下, 通过并行解码实现了 3-10 倍的推理加速. 特别是工业级闭源模型与开源学术模型的双轨发展, 验证了该范式的实际部署价值. 研究最后指出硬件适配优化和高效训练策略将成为未来突破的关键方向. |
| 2025/08/13 | 效率提升 | [Speed Always Wins: A Survey on Efficient Architectures for Large Language Models](https://arxiv.org/abs/2508.09834) | 上海 AI Lab | [Awesome-Efficient-Arch](https://github.com/weigao266/Awesome-Efficient-Arch) | [唯快不破: 上海 AI Lab 82 页综述带你感受 LLM 高效架构的魅力](https://www.jiqizhixin.com/articles/2025-08-25-12) |
| 2025/04/12 | 推理系统 | [A Survey of Frontiers in LLM Reasoning: Inference Scaling, Learning to Reason, and Agentic Systems](https://arxiv.org/abs/2504.09037) | 新加坡研究机构与高校 | 这篇综述的核心观点是, LLM 的推理研究正经历两大转变:<br> 一是从 "推理时扩展"(Inference Scaling)向 "学习推理"(Learning to Reason)的范式转变, 即从依赖提示工程和复杂解码策略, 转向通过专门的训练来内化模型的推理能力;<br> 二是从 "单一模型"(Standalone LLMs)向 "代理系统"(Agentic Systems)的架构演进, 即从单个 LLM 独立解决问题, 演变为利用外部工具或多个智能体协作来完成复杂任务. 论文通过其独特的二维分类法, 为理解这一快速发展的领域提供了一个全面的分析框架. 参见 [新加坡研究机构与高校发布最新 Reasoning 综述, 从推理扩展、学习推理到 Agent 系统](https://blog.csdn.net/qq_27590277/article/details/147262739) |


[Mobile Edge Intelligence for Large Language Models: A Contemporary Survey](https://arxiv.org/abs/2407.18921)
[Edge Intelligence: Architectures, Challenges, and Applications](https://arxiv.org/abs/2003.12172)
[A Survey on Model Compression for Large Language Models](https://arxiv.org/abs/2308.07633)
| NA | NA | [Towards Efficient Generative Large Language Model Serving: ASurvey from Algorithms to Systems](https://arxiv.org/abs/2312.15234) | NA | NA | [知乎 -- 路漫漫独求索 --LLM 推理加速技术简介](https://zhuanlan.zhihu.com/p/691360124)
[A Survey of Techniques for Maximizing LLM Performance]()
[Large Language Models: A Survey](https://arxiv.org/abs/2402.06196)
[A Survey of Large Language Models](https://arxiv.org/abs/2303.18223)
[Beyond Efficiency: A Systematic Survey of Resource-Efficient Large Language Models](https://arxiv.org/abs/2401.00625)
[The Efficiency Spectrum of Large Language Models: An Algorithmic Survey](https://arxiv.org/abs/2312.00678)



[A Survey on Mixture of Experts](https://arxiv.org/abs/2407.06204)
[MoE-Infinity: Offloading-Efficient MoE Model Serving](https://arxiv.org/abs/2401.14361)
[OLMoE: Open Mixture-of-Experts Language Models](https://arxiv.org/abs/2409.02060)
[Deja Vu: Contextual Sparsity for Efficient LLMs at Inference Time](https://arxiv.org/abs/2310.17157)


## 5.3 paper plaza
-------


| 时间 | 分类 | Survey | 作者 | GitHub | 描述 |
|:---:|:----:|:------:|:---:|:------:|:----:|
| 2024/09/23 | 日常论文精选 | [metame-ai/awesome-llm-plaza](https://github.com/metame-ai/awesome-llm-plaza) | [metame-ai](https://github.com/metame-ai/awesome-llm-plaza) | [awesome-llm-plaza](https://github.com/metame-ai/awesome-llm-plaza) | 日常论文精选 |
| 2024/10/25 | 日常论文精选 | [xianshang33/llm-paper-daily](https://github.com/xianshang33/llm-paper-daily) | [xianshang33](https://github.com/xianshang33/llm-paper-daily) | [xianshang33/llm-paper-daily](https://github.com/xianshang33/llm-paper-daily) | 日常论文精选 |
| 2024/11/25 | 日常论文速递 | NA | NA | [叶子的技术碎碎念 - 每周 AI 论文速递](http://leafw.cn) | NA |
| 2026/06/02 | 日常论文速递 | NA | [Sophon Papers](https://sophon.at/papers) | 聚焦前沿 AI 大模型/智能体(Agent)领域的小众前沿论文收录平台, 主打最新预印本、实验室前沿技术论文汇总, 以 2026 年新发 AI 研究为核心, 收录全球高校、国内头部 AI 实验室、大厂研究院的 Agent、多模态、大模型推理、AI 安全、科研自动化等方向未正式见刊的前沿论文, 对标小型垂直版 arXiv(AI Agent 细分赛道). |

## 5.4 blog
-------

| 文章 | 描述 |
|:---:|:---:|
| [零基础入门深度学习(8) - Transformer (1/3)](https://zybuluo.com/hanbingtao/note/2600518) | 详细介绍了全连接神经网络、卷积神经网络、循环神经网络等, 并继续从模型结构这个角度出发, 介绍 Transformer. 第一部分是基础知识的介绍; 第二部分重点讲述 transformer 的注意力机制, 这也是它的核心部分; 第三部分讲述模型的整体结构, 以及训练和推理. |
| [2026年AI学习路线图: AI硬核玩家必看！附100多篇经典论文免费下载](https://mp.weixin.qq.com/s/aM4Ma8NFobp8iBXNOSSv4g) | 对 [The 2025 AI Engineer Readling List](https://www.latent.space/p/2025-papers) 的解读, 对 Latent Space 推荐的的 2025 年必读论 50 篇论文以及提到的论文, 共计 123 篇. 涵盖了 AI 领域方方面技术, 从文本、生图、视频模型, 到 RAG、Prompt 等技术. |
| [The State Of LLMs 2025: Progress, Problems, and Predictions](https://magazine.sebastianraschka.com/p/state-of-llms-2025) | Ahead of AI 的 2025 总结. |
| [LLM 推理全过程的维度变化与核心公式](https://research.frankk.site/llm-inference-walkthrough) | LLM 在推理过程中, tensor维度的流转过程 |
| [逐层分解Transformer](https://v11enp9ok1h.feishu.cn/wiki/HkKlw30wpiGrSRkDncZclgN2nQd) | 这份文档逐层拆解了 Transformer 的结构与核心原理. Transformer 用词嵌入 + 位置嵌入做输入, 通过 6 层 Encoder + 6 层 Decoder和多头自注意力并行建模全局依赖, 实现高效序列建模. |
| [2026/06/28, Avi Chawla @_avichawla, How LLM Inference Works, Clearly Explained.](https://x.com/_avichawla/status/2071201619530956863) | 介绍 Transformer 是怎么运行的 |
| [2026/06/25, 程序员Left @coder_left, 大模型里面到底装了什么东西? 都有哪些功能? ](https://x.com/coder_left/status/2070058106210730362) | 用最通俗易懂的语言讲解 Transformer. |
| [2026/06/30, snowboat @snowboat84AI 大V人物小传(上)](https://x.com/snowboat84/status/2071743676649509122) | NA       |

<br>

*   本作品 / 博文 ([AderStep - 紫夜阑珊 - 青伶巷草 Copyright ©2013-2017](http://blog.csdn.net/gatieme) ), 由 [成坚 (gatieme)](http://blog.csdn.net/gatieme) 创作.

*   采用 <a rel="license"href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt=" 知识共享许可协议 "style="border-width:0"src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png"/></a><a rel="license"href="http://creativecommons.org/licenses/by-nc-sa/4.0/"> 知识共享署名 - 非商业性使用 - 相同方式共享 4.0 国际许可协议 </a> 进行许可. 欢迎转载、使用、重新发布, 但务必保留文章署名 [成坚 gatieme](http://blog.csdn.net/gatieme) (包含链接: http://blog.csdn.net/gatieme), 不得用于商业目的.

*   基于本文修改后的作品务必以相同的许可发布. 如有任何疑问, 请与我联系.

*   ** 转载请务必注明出处, 谢谢, 不胜感激 **
<br>
