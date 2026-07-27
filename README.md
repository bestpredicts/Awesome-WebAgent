
# Awesome-WebAgent: A Curated Collection of Papers and Resources

[](https://www.google.com/search?q=https://github.com/your-username/your-repo-name)
[](https://www.google.com/search?q=https://github.com/your-username/your-repo-name/pulls)
[](https://arxiv.org/abs/2506.18096)

This repository provides a curated collection of seminal papers and resources on **Deep Research (DR) Agents**. Our goal is to systematically map the research landscape, formulate core concepts, and provide a centralized hub for researchers and practitioners in this rapidly evolving field.

The resources are continuously updated to include cutting-edge research. We encourage community contributions to help maintain the comprehensiveness of this collection.



## Table of Contents

1.  [Search Engine Integration](https://www.google.com/search?q=%23search-engine-integration)
2.  [Tool Use](https://www.google.com/search?q=%23tool-use)
3.  [Architecture & Workflow](https://www.google.com/search?q=%23architecture--workflow)
      * [Static Workflow](https://www.google.com/search?q=%23static-workflow)
      * [Dynamic Single-Agent Workflow](https://www.google.com/search?q=%23dynamic-single-agent-workflow)
      * [Dynamic Multi-Agent Workflow](https://www.google.com/search?q=%23dynamic-multi-agent-workflow)
4.  [Tuning Methods](https://www.google.com/search?q=%23tuning-methods)
5.  [Benchmarks](https://www.google.com/search?q=%23benchmarks)
6.  [Contributing](https://www.google.com/search?q=%23contributing)
7.  [Citation](https://www.google.com/search?q=%23citation)

-----


## Search Engine Integration

\<details open\>
\<summary\>📊 \<b\>Comparison of Search Engine Integration Methods\</b\>\</summary\>

| Legend | ✔️ Primary focus | 🟫 Secondary/minor focus | — Not present |
| :--- | :---: | :---: | :---: |
| **DR Agent** | **API** | **Browser** | **GAIA** | **HLE** | **QA Datasets** | **Base Model(s)** |
| Avatar | 🟫 | — | — | — | Stark | Claude-3-Opus, GPT-4 |
| CoSearch-Agent | ✔️ | — | — | — | — | GPT-3.5-turbo |
| MMAC-Copilot | ✔️ | — | ✔️ | — | — | GPT-3.5, GPT-4 |
| Storm | 🟫 | — | — | — | FreshWiki | GPT-3.5-turbo |
| OpenResearcher | ✔️ | — | — | — | Private QA | DeepSeek-V2-Chat |
| The AI Scientist | ✔️ | — | — | — | MLE-Bench | GPT-4o, o1-mini, o1-preview |
| Gemini DR | ✔️ | ✔️ | — | ✔️ | GPQA | Gemini-2.0-Flash |
| Agent Laboratory | ✔️ | — | — | — | MLE-Bench | GPT-4o, o1-preview |
| Search-o1 | ✔️ | — | — | — | GPQA·NQ·TriviaQA | QwQ-32B-preview |
| WebWalker | — | — | — | — | WebWalkerQA | GPT-4o, Qwen-2.5 |
| Agentic Reasoning | ✔️ | — | — | — | GPQA | DeepSeek-R1, Qwen2.5 |
| AutoAgent | — | ✔️ | ✔️ | — | — | Claude-Sonnet-3.5 |
| Grok DeepSearch | ✔️ | ✔️ | — | — | GPQA | Grok 3 |
| OpenAI DR | — | ✔️ | ✔️ | ✔️ | ✔️ | GPT-o3 |
| Perplexity DR | ✔️ | 🟫 | — | ✔️ | SimoleQA | Flexible |
| Towards an AI Co-Scientist | ✔️ | — | — | — | GPQA | Gemini 2.0 |
| Nouswise | — | — | — | — | — | — |
| AgentRxiv | ✔️ | — | — | — | GPQA·MedQA | GPT-4o-mini |
| Agent-R1 | ✔️ | — | — | — | HotpotQA | Qwen2.5-1.5B-Inst |
| AutoGLM Rumination | — | ✔️ | — | — | GPQA | GLM-Z1-Air |
| Copilot Researcher | — | ✔️ | — | — | — | o3-mini |
| H2O.ai DR | ✔️ | ✔️ | ✔️ | — | — | h2ogpt-oasst1-512-12b |
| Manus | ✔️ | ✔️ | — | — | — | Claude3.5, GPT-4o |
| OpenManus | ✔️ | ✔️ | — | — | — | Claude3.5, GPT-4o |
| OWL | ✔️ | ✔️ | ✔️ | — | — | DeepSeek-R1, Gemini-2.5-Pro, GPT-4o |
| R1-Searcher | 🟫 | — | — | — | 2WikiMultiHopQA, HotpotQA | Llama3.1-8B-Inst, Qwen2.5-7B |
| ReSearch | 🟫 | — | — | — | 2WikiMultiHopQA, HotpotQA | Qwen2.5-7B, Qwen2.5-7B-Inst |
| Search-R1 | 🟫 | — | — | — | 2WikiMultiHopQA, HotpotQA, NQ, TriviaQA | Llama3.2-3B, Qwen2.5-3B/7B |
| DeepResearcher | — | ✔️ | — | — | HotpotQA, NQ, TriviaQA | Qwen2.5-7B-Inst |
| Genspark Super Agent | ✔️ | ✔️ | ✔️ | — | — | *Mixture of 9 LLMs* |
| WebThinker | ✔️ | — | ✔️ | ✔️ | GPQA, WebWalkerQA | QwQ-32B |
| SWIRL | — | ✔️ | — | — | HotQA, BeerQA | Gemma 2-27B |
| SimpleDeepSearcher | — | ✔️ | ✔️ | — | 2WikiMultiHopQA | Qwen-2.5-7B/32B-In, DeepSeek-D-Qwen-2.5-32B, QwQ-32B |
| Suna AI | ✔️ | ✔️ | — | — | — | GPT-4o, Claude |
| AgenticSeek | — | ✔️ | — | — | — | GPT-4o, DeepSeek-R1, Claude |
| Alita | ✔️ | ✔️ | ✔️ | — | PathVQA | GPT-4o, Claude-Sonnet-4 |
| DeerFlow | ✔️ | — | — | — | — | Doubao-1.5-Pro-32k, DeepSeek-R1, GPT-4o, Qwen |
| PANGU DEEPDIVER | ✔️ | — | — | — | C-SimpleQA, HotpotQA, ProxyQA | Pangu-7B-Reasoner |
| WebDancer | ✔️ | — | ✔️ | — | GAIA, WebWalkerQA | Qwen-2.5, QwQ-32B, DeepSeek-R1, GPT-4o |
| O-agents | ✔️ | — | ✔️ | — | — | GPT-4o, GPT-4.1, Claude-3.7-Sonnet, DeepSeek-R1, Gemini-2.5 |
| Kimi-Researcher | ✔️ | ✔️ | — | ✔️ | SimpleQA | Kimi k1.5/k2 |
| WebSailor | ✔️ | — | ✔️ | — | SimpleQA | Qwen-2.5 |
| Agent-KB | ✔️ | — | ✔️ | — | SWE-bench | GPT-4o, GPT-4.1, Claude-3.7-Sonnet, o3-mini, Qwen-3, DeepSeek-R1 |
| WebShaper | ✔️ | — | ✔️ | — | WebWalkerQA | Qwen-2.5, QwQ-32B |
| Deep Researcher w/ TTD | ✔️ | — | ✔️ | ✔️ | — | Gemini-2.5-Pro |
| ChatGPT-Agent | — | — | — | — | — | — |
| AWorld | ✔️ | ✔️ | ✔️ | — | HotpotQA | Gemini-2.5-Pro, GPT-4o |
| Cognitive Kernel-Pro | ✔️ | ✔️ | ✔️ | — | AgentWebQA, WebWalkerQA, Multi-hop URLQA, DocBench, TableBench | Claude-3.7-Sonnet, CK-Pro-8B |
| WebWatcher | ✔️ | — | — | ✔️ | Browsercom-VL, LiveVQA, MMSearch | Qwen-2.5-VL-32B |
| WideSearch | ✔️ | — | — | — | WideSearch | DeepSeek-R1, Doubao-Seed-1.6, Claude Sonnet 4, Gemini-2.5-Pro |
| MiroRL | ✔️ | — | ✔️ | — | — | Qwen3-14B |
| Atom-Searcher | — | ✔️ | — | — | HotpotQA, NQ, TriviaQA | Qwen2.5-7B-Inst |
\</details\>

-----

## Tool Use

\<details open\>
\<summary\>📊 \<b\>Comparison of Tool Use Capabilities\</b\>\</summary\>

| Legend | ✔️ Involved | 🟫 Not Disclosed | — Not present |
| :--- | :---: | :---: | :---: |
| **DR Agent** | **Code Interpreter** | **Data Analytics** | **Multimodal** | **Release Date** |
| CoSearchAgent | — | ✔️ | — | Feb-2024 |
| Storm | ✔️ | — | — | Jul-2024 |
| The AI Scientist | ✔️ | — | — | Aug-2024 |
| Agent Laboratory | ✔️ | — | — | Jan-2025 |
| Agentic Reasoning | ✔️ | — | — | Feb-2025 |
| AutoAgent | ✔️ | — | ✔️ | Feb-2025 |
| Genspark DR | ✔️ | ✔️ | ✔️ | Feb-2025 |
| Grok DeepSearch | ✔️ | ✔️ | ✔️ | Feb-2025 |
| OpenAI DR | ✔️ | ✔️ | ✔️ | Feb-2025 |
| Perplexity DR | ✔️ | ✔️ | ✔️ | Feb-2025 |
| Towards an AI co-scientist | — | ✔️ | ✔️ | Feb-2025 |
| Agent-R1 | ✔️ | — | — | Mar-2025 |
| AutoGLM Romination | ✔️ | — | ✔️ | Mar-2025 |
| Copilot Researcher | ✔️ | ✔️ | 🟫 | Mar-2025 |
| Manus | ✔️ | ✔️ | ✔️ | Mar-2025 |
| OpenManus | ✔️ | ✔️ | — | Mar-2025 |
| OWL | ✔️ | ✔️ | ✔️ | Mar-2025 |
| H2O.ai DR | ✔️ | ✔️ | ✔️ | Mar-2025 |
| Genspark Super Agent | ✔️ | ✔️ | ✔️ | Apr-2025 |
| WebThinker | ✔️ | — | — | Apr-2025 |
| Suna Ai | ✔️ | ✔️ | — | Apr-2025 |
| Tool-Star | ✔️ | ✔️ | — | May-2025 |
| AgenticSeek | ✔️ | ✔️ | — | May-2025 |
| Alita | ✔️ | 🟫 | 🟫 | May-2025 |
| DeerFlow | ✔️ | ✔️ | — | May-2025 |
| O-agents | ✔️ | ✔️ | ✔️ | Jun-2025 |
| Kimi-Researcher | ✔️ | ✔️ | — | Jun-2025 |
| Agent-KB | ✔️ | ✔️ | ✔️ | Jul-2025 |
| AWorld | ✔️ | ✔️ | ✔️ | Jul-2025 |
| Cognitive Kernel-Pro | ✔️ | ✔️ | ✔️ | Aug-2025 |
| WebWatcher | ✔️ | ✔️ | ✔️ | Aug-2025 |
| MiroRL | ✔️ | ✔️ | — | Aug-2025 |

\</details\>

-----

## Architecture & Workflow

This section categorizes DR Agents based on their operational workflows, from statically defined processes to dynamic and collaborative multi-agent systems.

\<p align="center"\>
\<img src="assets/figure2v5.png" alt="Architecture & Workflow" width="70%"\>
\</p\>

### Static Workflow

  * **[AvaTaR: Optimizing LLM Agents for Tool Usage via Contrastive Reasoning](https://arxiv.org/abs/2406.11200)** [](https://www.google.com/search?q=%5Bhttps://github.com/zou-group/avatar%5D\(https://github.com/zou-group/avatar\))
  * **[Agent Laboratory: Using LLM Agents as Research Assistants](https://arxiv.org/abs/2501.04227)** [](https://www.google.com/search?q=%5Bhttps://github.com/SamuelSchmidgall/AgentLaboratory%5D\(https://github.com/SamuelSchmidgall/AgentLaboratory\))
  * **[CoSearchAgent: A Lightweight Collaborative Search Agent with Large Language Models](https://arxiv.org/abs/2402.06360)** [](https://github.com/pygongnlp/CoSearchAgent)
  * **[AgentRxiv: Towards Collaborative Autonomous Research](https://agentrxiv.github.io/)** [](https://github.com/SamuelSchmidgall/AgentLaboratory)
  * **[The AI Scientist: Towards Fully Automated Open-Ended Scientific Discovery](https://arxiv.org/abs/2408.06292)** [](https://github.com/SakanaAI/AI-Scientist)
  * **[Nouswise](https://nouswise.com/homepage)**

### Dynamic Single-Agent Workflow

  * **[OpenResearcher: Unleashing AI for Accelerated Scientific Research](https://arxiv.org/abs/2408.06941)** [](https://www.google.com/search?q=%5Bhttps://github.com/GAIR-NLP/OpenResearcher%5D\(https://github.com/GAIR-NLP/OpenResearcher\))
  * **[Search‑o1: Agentic Search‑Enhanced Large Reasoning Models](https://arxiv.org/abs/2501.05366)** [](https://www.google.com/search?q=%5Bhttps://github.com/sunnynexus/Search-o1%5D\(https://github.com/sunnynexus/Search-o1\))
  * **[Agentic Reasoning: Reasoning LLMs with Tools for the Deep Research](https://arxiv.org/abs/2502.04644)** [](https://github.com/theworldofagents/Agentic-Reasoning)
  * **[Agent‑R1: Training Powerful LLM Agents with End‑to‑End Reinforcement Learning](https://github.com/0russwest0/Agent-R1)** [](https://github.com/0russwest0/Agent-R1)
  * **[R1‑Searcher: Incentivizing the Search Capability in LLMs via Reinforcement Learning](https://arxiv.org/abs/2503.05592)** [](https://github.com/RUCAIBox/R1-Searcher)
  * **[Search‑R1: Training LLMs to Reason and Leverage Search Engines with Reinforcement Learning](https://arxiv.org/abs/2503.09516)** [](https://github.com/PeterGriffinJin/Search-R1)
  * **[DeepResearcher: Scaling Deep Research via Reinforcement Learning in Real‑world Environments](https://arxiv.org/abs/2504.03160)** [](https://github.com/GAIR-NLP/DeepResearcher)
  * **[WebThinker: Empowering Large Reasoning Models with Deep Research Capability](https://arxiv.org/abs/2504.21776)** [](https://github.com/RUC-NLPIR/WebThinker)
  * **[SimpleDeepSearcher: Deep Information Seeking via Web‑Powered Reasoning Trajectory Synthesis](https://github.com/RUCAIBox/SimpleDeepSearcher)** [](https://github.com/RUCAIBox/SimpleDeepSearcher)
  * **[Alita: Generalist Agent Enabling Scalable Agentic Reasoning with Minimal Predefinition and Maximal Self‑Evolution](https://arxiv.org/pdf/2505.20286)**
  * **[O-agents](https://github.com/OPPO-PersonalAI/OAgents)** [](https://www.google.com/search?q=%5Bhttps://github.com/OPPO-PersonalAI/OAgents%5D\(https://github.com/OPPO-PersonalAI/OAgents\))
  * **[WebDancer](https://github.com/Alibaba-NLP/WebAgent)** [](https://www.google.com/search?q=%5Bhttps://github.com/Alibaba-NLP/WebAgent%5D\(https://github.com/Alibaba-NLP/WebAgent\))
  * **[WebSailor](https://github.com/Alibaba-NLP/WebAgent)** [](https://github.com/Alibaba-NLP/WebAgent)
  * **[WebShaper](https://github.com/Alibaba-NLP/WebAgent)** [](https://github.com/Alibaba-NLP/WebAgent)
  * **[Kimi-Researcher](https://github.com/MoonshotAI/Kimi-Researcher)** [](https://github.com/MoonshotAI/Kimi-Researcher)
  * **[WebWatcher](https://github.com/Alibaba-NLP/WebAgent)** [](https://github.com/Alibaba-NLP/WebAgent)
  * **[Cognitive Kernel-Pro](https://github.com/Tencent/CognitiveKernel-Pro)** [](https://github.com/Tencent/CognitiveKernel-Pro)
  * **[Tool-Star](https://github.com/dongguanting/Tool-Star)** [](https://github.com/dongguanting/Tool-Star)
  * **[MiroRL](https://github.com/MiroMindAI/MiroRL)** [](https://github.com/MiroMindAI/MiroRL)
  * **[ReSearch: Learning to Reason with Search for LLMs via Reinforcement Learning](https://github.com/Agent-RL/ReSearch)** [](https://github.com/Agent-RL/ReSearch)
  * **[Suna AI](https://github.com/kortix-ai/suna)** [](https://github.com/kortix-ai/suna)
  * **[AgenticSeek](https://github.com/Fosowl/agenticSeek)** [](https://github.com/Fosowl/agenticSeek)
  * **Industrial Implementations**: [Open AI Deep Research](https://openai.com/index/introducing-deep-research/), [Google Gemini Deep Research](https://gemini.google/overview/deep-research/), [Grok Deep Search](https://x.ai/news/grok-3), [Perplexity Deep Research](https://www.perplexity.ai/hub/blog/introducing-perplexity-deep-research), [H2O.ai Deep Research](https://h2o.ai/), [AutoGLM Rumination](https://autoglm-research.zhipuai.cn/), [Chat-Agent](https://openai.com/zh-Hans-CN/index/introducing-chatgpt-agent/)
  * **[Atom-Searcher](https://github.com/antgroup/Research-Venus)** [](https://github.com/antgroup/Research-Venus)

### Dynamic Multi-Agent Workflow

  * **[Assisting in Writing Wikipedia-like Articles From Scratch with Large Language Models](https://arxiv.org/abs/2402.14207)**
  * **[AutoAgent: A Fully-Automated and Zero-Code Framework for LLM Agents](https://arxiv.org/pdf/2502.05957)** [](https://github.com/HKUDS/AutoAgent)
  * **[OpenManus](https://github.com/mannaandpoem/OpenManus)** [](https://github.com/mannaandpoem/OpenManus)
  * **[Manus](https://manus.im/)**
  * **[OWL](https://github.com/camel-ai/owl)** [](https://www.google.com/search?q=%5Bhttps://github.com/camel-ai/owl%5D\(https://github.com/camel-ai/owl\))
  * **[PANGU DEEPDIVER: ADAPTIVE SEARCH INTENSITY SCALING VIA OPEN-WEB REINFORCEMENT LEARNING](https://arxiv.org/pdf/2505.24332)**
  * **[DeerFlow](https://github.com/bytedance/deer-flow)** [](https://www.google.com/search?q=%5Bhttps://github.com/bytedance/deer-flow%5D\(https://github.com/bytedance/deer-flow\))
  * **[MMAC-Copilot](https://arxiv.org/abs/2404.18074)**
  * **[Agent KB](https://github.com/OPPO-PersonalAI/Agent-KB)** [](https://www.google.com/search?q=%5Bhttps://github.com/OPPO-PersonalAI/Agent-KB%5D\(https://github.com/OPPO-PersonalAI/Agent-KB\))
  * **[Towards an AI co-scientist](https://arxiv.org/abs/2502.18864)**
  * **[WebWalker](https://github.com/Alibaba-NLP/WebWalker)** [](https://www.google.com/search?q=%5Bhttps://github.com/Alibaba-NLP/WebWalker%5D\(https://github.com/Alibaba-NLP/WebWalker\))
  * **[AWorld](https://github.com/inclusionAI/AWorld)** [](https://github.com/inclusionAI/AWorld)
  * **[Atom-Searcher](https://github.com/antgroup/Research-Venus)** [](https://github.com/antgroup/Research-Venus)
  * **Industrial Implementations**: [H2O.ai Deep Research](https://h2o.ai/), [Copilot Researcher](https://www.microsoft.com/en-us/microsoft-365/blog/2025/03/25/introducing-researcher-and-analyst-in-microsoft-365-copilot/), [Genspark Super Agent](https://www.genspark.ai/)

-----

## Tuning Methods

\<details open\>
\<summary\>📊 \<b\>Comparison of Model Tuning Methodologies\</b\>\</summary\>

| Legend | ✔️ Implemented | 🟫 Details Unknown | — Not present |
| :--- | :---: | :---: | :--- | :--- | :--- |
| **DR Agent** | **SFT** | **RL** | **Base Model** | **Data** | **Reward Design** |
| Gemini DR | 🟫 | 🟫 | Gemini-2.0-Flash | — | 🟫 |
| WebWalker | — | — | GPT-4o, Qwen-2.5 (7–72B) | WebWalkerQA | — |
| Grok DeepSearch | — | 🟫 | Grok 3 | — | 🟫 |
| OpenAI DR | — | 🟫 | GPT-o3 | — | 🟫 |
| Agentic Reasoning | ✔️ | — | DeepSeek-R1, Qwen2.5 | GPQA | Rule-Outcome |
| AutoAgent | — | ✔️ | Claude-Sonnet-3.5 | — | — |
| Towards an AI co-scientist | — | — | Gemini 2.0 | — | — |
| Agent-R1 | — | PPO · Reinforce++ · GRPO | Qwen2.5-1.5B-Inst | HotpotQA | Rule-Outcome |
| AutoGLM Rumination | 🟫 | 🟫 | GLM-Z1-Air | — | 🟫 |
| H2O.ai DR | ✔️ | 🟫 | h2ogpt-oasst1-512-12b | — | 🟫 |
| Copilot Researcher | 🟫 | 🟫 | o3-mini | — | — |
| ReSearch | — | GRPO | Qwen2.5-7B/32B-Inst | 2WikiMultiHopQA | Rule-Outcome |
| R1-Searcher | ✔️ | Reinforce++ · GRPO | Qwen2.5-7B/LLaMA-3.1-8B-Inst | 2WikiMultiHopQA · HotpotQA | Rule-Outcome |
| Search-R1 | ✔️ | PPO · GRPO | Qwen2.5-3B/7B · LLaMA3.2-3B-Inst | NQ · HotpotQA | Rule-Outcome |
| Nouswise | 🟫 | 🟫 | Nouswise | — | 🟫 |
| DeepResearcher | — | GRPO | Qwen2.5-7B-Inst | NQ · HotpotQA | Rule-Outcome |
| Genspark Super Agent | — | 🟫 | Mixture of Agents | — | 🟫 |
| WebThinker | ✔️ | Iterative Online DPO | QwQ-32B | Expert Dataset | Rule-Outcome |
| SWIRL | — | Offline-RL | Gemma 2-27B | HotPotQA | — |
| SimpleDeepSearcher | ✔️ | PPO | Qwen-2.5-7B/32B-In, Deepseek-Distilled-Qwen-32B, QwQ-32B | NQ, HotpotQA, 2WikiMultiHopQA, Musique, SimpleQA, MultiHop-RAG | Process-based reward |
| PANGU DEEPDIVER | ✔️ | GRPO | Pangu-7B-Reasoner | WebPuzzle | Rule-Outcome |
| Tool-Star | ✔️ | GRPO | Qwen-2.5 | NuminaMath, HotpotQA, 2WikiMultiHopQA | Rule-Outcome |
| WebDancer | ✔️ | DAPO | Qwen-2.5-7B/32B, QwQ-32B, DeepSeek-R1, GPT-4o | CRAWLQA, E2HQA | Rule-Outcome |
| O-agents | — | — | GPT-4o, GPT-4.1, Claude-3.7-Sonnet, DeepSeek-R1, Gemini-2.5 | — | — |
| Kimi-Researcher | — | REINFORCE | Kimi k1.5/k2 | — | Rule-Outcome |
| WebSailor | ✔️ | DUPO | Qwen-2.5-3B/7B/32B/72B | SailorFog-QA | Rule-Outcome |
| Agent-KB | — | — | GPT-4o, GPT-4.1, Claude-3.7-Sonnet, o3-mini, Qwen-3 32B, DeepSeek-R1 | — | — |
| WebShaper | ✔️ | GRPO | Qwen-2.5-3B/7B/32B/72B, QwQ-32B | WebShaper | Rule-Outcome |
| Cognitive Kernel-Pro | ✔️ | — | Claude-3.7-Sonnet, CK-Pro-8B | OpenWebVoyager, Multi-hop URLQA, AgentWebQA, WebWalkerQA, DocBench, TableBench | — |
| WebWatcher | — | GRPO | Qwen-2.5-VL-32B | BrowseComp-VL, Long-tail VQA, Hard VQA | Rule-Outcome |
| MiroRL | ✔️ | GRPO | Qwen3-14B | MiroRL-GenQA | Rule-Outcome |
| Atom-Searcher | ✔️ | GRPO | Qwen2.5-7B-Inst | 2WikiMultiHopQA · HotpotQA | Atomic Thought Reward (ATR) |

\</details\>

-----

## Benchmarks

This section provides an overview of performance metrics for various DR Agents on key academic benchmarks.

### Complementary Web-Agent Benchmarks

- **[ClawBench](https://github.com/reacher-z/ClawBench)** ([paper](https://arxiv.org/abs/2604.08523), [project](https://claw-bench.com/)) — An open benchmark for browser agents completing everyday tasks on 144 live websites, with isolated Docker runs, request-level outcome checks, and replayable action, screenshot, network, and message traces. It complements QA-focused deep-research benchmarks with end-to-end web interaction evaluation.

\<details open\>
\<summary\>📊 \<b\>QA Benchmark Performance (Hotpot / 2Wiki / NQ / TQ / GPQA)\</b\>\</summary\>

Atom-Searcher consistently outperforms both training-based and prompt-based methods. All scores are F1 scores.

| **Type** | **Method** | **NQ** | **TQ** | **HotpotQA** | **2Wiki** | **Musique** | **Bamboogle** | **PopQA** |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Prompt Based | Search-al-Web | 32.4 | 58.9 | 33.0 | 30.9 | 14.7 | 46.6 | 38.3 |
| Training Based | Search-R1-Instruct | 33.1 | 44.7 | 45.7 | 43.4 | 26.5 | 45.0 | 43.0 |
| | R1-Searcher | 35.4 | 73.1 | 44.8 | 59.4 | 22.8 | 64.8 | 42.7 |
| | DeepResearcher | 39.6 | 78.4 | 52.8 | 59.7 | 27.1 | **71.0** | 48.5 |
| | **Atom-Searcher (Ours)** | **44.0** | **81.8** | **57.3** | **66.9** | **27.6** | 70.7 | **50.3** |
\</details\>

\<details open\>
\<summary\>📊 \<b\>GAIA Benchmark Performance (Test and Validation Sets)\</b\>\</summary\>

| DR Agent | Base Model | GAIA L-1 | L-2 | L-3 | Average | Release | Split |
| :--- | :--- | :---: | :---: | :---: | :---: | :--- | :---: |
| MMAC-Copilot | GPT-3.5, GPT-4 | 45.16 | 20.75 | 6.12 | 25.91 | [Mar-2024](https://arxiv.org/abs/2404.18074) | Test |
| H2O.ai DR | Claude-3.7-Sonnet | 89.25 | **79.87** | **61.22** | **79.73** | [Mar-2025](https://h2o.ai/) | Test |
| Alita | Claude-Sonnet-4, GPT-4o | **92.47** | 71.70 | 55.10 | 75.42 | [May-2025](https://arxiv.org/pdf/2505.20286) | Test |
| Agent-KB | GPT-4.1, Claude-3.7 | 84.91 | 74.42 | 57.69 | 75.15 | [Jul-2025](https://arxiv.org/abs/2507.06229) | Test |
| O-agents | Claude-3.7 | 83.02 | 74.42 | 53.85 | 73.93 | [Jun-2025](https://arxiv.org/abs/2506.15741) | Test |
| WebDancer | QwQ-32B | 61.5 | 50.0 | 25.0 | 51.5 | [May-2025](https://arxiv.org/abs/2505.22648) | Test |
| WebShaper | Qwen-2.5-72B | 69.2 | 63.4 | 16.6 | 60.1 | [Jul-2025](https://arxiv.org/abs/2507.15061) | Test |
| Deep Researcher w/ TTD | Gemini-2.5-Pro | — | — | — | 69.1 | [Jul-2025](https://arxiv.org/abs/2507.16075) | Test |
| Cognitive Kernel-Pro | Claude-3.7-Sonnet | 83.02 | 68.60 | 53.85 | 70.91 | [Aug-2025](https://arxiv.org/abs/2508.00414) | Test |
| AutoAgent | Claude-Sonnet-3.5 | 71.7 | 53.5 | 26.9 | 55.2 | [Feb-2025](https://arxiv.org/abs/2502.05957) | Dev |
| OpenAI DR | GPT-o3-customized | 78.7 | **73.2** | 58.0 | 67.4 | [Feb-2025](https://openai.com/index/introducing-deep-research/) | Dev |
| Manus | Claude 3.5, GPT-4o | 86.5 | 70.1 | 57.7 | 71.4 | [Mar-2025](https://manus.im/) | Dev |
| OWL | Claude-3.7-Sonnet | 84.9 | 68.6 | 42.3 | 69.7 | [Mar-2025](https://github.com/camel-ai/owl) | Dev |
| H2O.ai DR | h2ogpt-oasst1-512-12b | 67.92 | 67.44 | 42.31 | 63.64 | [Mar-2025](https://h2o.ai/) | Dev |
| Genspark Super Agent | Claude 3 Opus | **87.8** | 72.7 | 58.8 | **73.1** | [Apr-2025](https://www.genspark.ai/) | Dev |
| WebThinker | QwQ-32B | 53.8 | 44.2 | 16.7 | 44.7 | [Apr-2025](https://github.com/RUC-NLPIR/WebThinker) | Dev |
| SimpleDeepSearch | QwQ-32B | 50.5 | 45.8 | 13.8 | 43.9 | [Apr-2025](https://github.com/RUCAIBox/SimpleDeepSearcher) | Dev |
| Alita | Claude-Sonnet-4, GPT-4o | 75.15 | — | **87.27** | — | [May-2025](https://arxiv.org/pdf/2505.20286) | Dev |

\</details\>

-----

## Contributing

We welcome contributions to expand and improve this resource. If you have suggestions for missing papers, corrections, or other valuable additions, please **open an issue** to discuss your proposal or **submit a pull request** with your changes.

-----
