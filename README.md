<picture><source media="(prefers-color-scheme: dark) and (max-width: 700px)" srcset="./assets/hero-en-dark-mobile-v16.png"><source media="(max-width: 700px)" srcset="./assets/hero-en-light-mobile-v16.png"><source media="(prefers-color-scheme: dark)" srcset="./assets/hero-en-dark-v16.png"><img src="./assets/hero-en-light-v16.png" width="100%" alt="Steven Huang — agent harnesses, evaluation and self-improvement"></picture>

<p align="center">
  <a href="#user-content-projects"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/key-projects-en-dark-v16.svg"><img src="./assets/key-projects-en-light-v16.svg" width="115" alt="Projects"></picture></a>&nbsp;<a href="#user-content-open-source-contributions"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/key-opensource-en-dark-v16.svg"><img src="./assets/key-opensource-en-light-v16.svg" width="115" alt="Open source"></picture></a>&nbsp; <a href="https://www.linkedin.com/in/steven-sidi-huang/"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/key-linkedin-en-dark-v16.svg"><img src="./assets/key-linkedin-en-light-v16.svg" width="115" alt="LinkedIn"></picture></a>&nbsp;<a href="./README.zh-CN.md"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/key-language-en-dark-v16.svg"><img src="./assets/key-language-en-light-v16.svg" width="115" alt="简体中文"></picture></a>
</p>

I'm a computer science master's student at the University of Hong Kong and an intern at [Ant Group](https://www.antgroup.com/). I previously interned at [Cybopal](https://cybopal.com/) and [Kuaishou](https://www.kuaishou.com/). I work on agent evaluation and tool use. I recently tested [whether a coding agent’s recap is worth the extra model calls](https://remote-controlled-man.github.io/blog/agent-rsi/).

**[Personal website ↗](https://remote-controlled-man.github.io/)**  ·  [Arcade mode](https://remote-controlled-man.github.io/arcade/)    [huangshuaidi666@gmail.com](mailto:huangshuaidi666@gmail.com)

## Projects

<table>
<tr><td width="100%">
<a href="https://github.com/remote-controlled-man/skillfit"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-skillfit-en-dark-v17.svg"><img src="./assets/project-skillfit-en-light-v17.svg" width="470" alt="skillfit"></picture></a>
<p>Run two versions of a Skill on the same tasks in Codex CLI, Claude Code, or Kimi Code. See which tasks started failing and compare time and token use for each one.</p>
<p><a href="https://github.com/remote-controlled-man/skillfit/blob/main/benches/contrib/oss-mcp-use-utf8/README.md">Case study</a>  ·  <a href="https://github.com/remote-controlled-man/skillfit/blob/main/docs/reference/metrics.md">Methodology</a></p>
</td></tr>
</table>

<table>
<tr><td width="100%">
<a href="https://github.com/remote-controlled-man/opencode-mcp-output"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-replyfold-en-dark-v17.svg"><img src="./assets/project-replyfold-en-light-v17.svg" width="470" alt="Replyfold"></picture></a>
<p><a href="https://github.com/remote-controlled-man/mcp-output-probe">MCP Output Probe</a> shows what reaches the model. In an OpenCode chart test, Direct lost the JSON and Code Mode lost the SVG text. Replyfold preserved both alongside the PNG.</p>
<p><a href="https://github.com/remote-controlled-man/mcp-output-probe/blob/main/examples/compatibility.md">Client comparison</a>  ·  <a href="https://github.com/remote-controlled-man/opencode-mcp-output/blob/main/docs/real-tools.md">Chart example</a></p>
</td></tr>
</table>

<table>
<tr><td width="100%">
<a href="https://github.com/remote-controlled-man/roborundiff"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-roborundiff-en-dark-v17.svg"><img src="./assets/project-roborundiff-en-light-v17.svg" width="470" alt="RoboRunDiff"></picture></a>
<p>Pair robot evaluation logs by starting scenario to find regressions. In one shoe placement task, both runs scored zero, but the second agent reported success.</p>
<p><a href="https://github.com/remote-controlled-man/roborundiff#quick-start">Offline demo</a>  ·  <a href="https://github.com/remote-controlled-man/roborundiff/blob/main/docs/evidence.md">Reproduce 3,200 pairs</a></p>
</td></tr>
</table>

<table>
<tr><td width="100%">
<a href="https://github.com/remote-controlled-man/device-agent-arena"><picture><source media="(prefers-color-scheme: dark)" srcset="./assets/project-arena-en-dark-v17.svg"><img src="./assets/project-arena-en-light-v17.svg" width="470" alt="DeviceAgent Arena"></picture></a>
<p>Simulate device controls with instructions in Chinese. After a timeout, does the agent check the device state or repeat the command? The harness grades both the sequence of actions and the final state.</p>
<p><a href="https://github.com/remote-controlled-man/device-agent-arena/blob/main/docs/V2_7_LAYERED_EXPERIMENT_REPORT.md">Experiment report</a>  ·  <a href="https://github.com/remote-controlled-man/device-agent-arena/blob/main/docs/REPRODUCING_V2_7.md">Reproduce</a></p>
</td></tr>
</table>

<p><strong>Notes</strong>  ·  <a href="https://github.com/remote-controlled-man/llm-paper-wiki">LLM Paper Wiki</a>  ·  <a href="https://remote-controlled-man.github.io/agent-context-memory-guide/">Agent Context &amp; Memory Guide</a> <sub>(earlier reading)</sub></p>

## Open-source contributions

### 197 merged PRs · 38 upstream projects

<sub>As of 2026-12-23</sub>

| Project | PRs | Selected contributions |
| :--- | :---: | :--- |
| **[Transformers](https://github.com/huggingface/transformers)**<br>[![Transformers stars](https://img.shields.io/github/stars/huggingface/transformers?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/huggingface/transformers/stargazers)<br><sub>Model architectures and tooling</sub> | **[1](https://github.com/huggingface/transformers/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Forwarded audio options correctly in the Qwen3 Omni processor. [#50616](https://github.com/huggingface/transformers/pull/50616) |
| **[Tokenizers](https://github.com/huggingface/tokenizers)**<br>[![Tokenizers stars](https://img.shields.io/github/stars/huggingface/tokenizers?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/huggingface/tokenizers/stargazers)<br><sub>Tokenizer library</sub> | **[1](https://github.com/huggingface/tokenizers/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Documented how added tokens match at word boundaries. [#2855](https://github.com/huggingface/tokenizers/pull/2855) |
| **[Sentence Transformers](https://github.com/huggingface/sentence-transformers)**<br>[![Sentence Transformers stars](https://img.shields.io/github/stars/huggingface/sentence-transformers?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/huggingface/sentence-transformers/stargazers)<br><sub>Text embedding and reranking models</sub> | **[1](https://github.com/huggingface/sentence-transformers/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Prevented concurrent inference calls from sharing a process pool. [#4356](https://github.com/huggingface/sentence-transformers/pull/4356) |
| **[Hugging Face Hub](https://github.com/huggingface/huggingface_hub)**<br>[![Hugging Face Hub stars](https://img.shields.io/github/stars/huggingface/huggingface_hub?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/huggingface/huggingface_hub/stargazers)<br><sub>Model and dataset hub client</sub> | **[1](https://github.com/huggingface/huggingface_hub/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Honored force_download when repository metadata cannot be fetched. [#5351](https://github.com/huggingface/huggingface_hub/pull/5351) |
| **[TorchRL](https://github.com/pytorch/rl)**<br>[![TorchRL stars](https://img.shields.io/github/stars/pytorch/rl?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/pytorch/rl/stargazers)<br><sub>PyTorch reinforcement learning library</sub> | **[1](https://github.com/pytorch/rl/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Corrected the Pendulum quickstart policy observation example. [#4856](https://github.com/pytorch/rl/pull/4856) |
| **[FastEmbed](https://github.com/qdrant/fastembed)**<br>[![FastEmbed stars](https://img.shields.io/github/stars/qdrant/fastembed?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/qdrant/fastembed/stargazers)<br><sub>Embedding model inference</sub> | **[2](https://github.com/qdrant/fastembed/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed miniCOIL sparse index collisions and EXIF-aware JPEG sizing. [#881](https://github.com/qdrant/fastembed/pull/881) [#911](https://github.com/qdrant/fastembed/pull/911) |
| **[llama-cpp-python](https://github.com/abetlen/llama-cpp-python)**<br>[![llama-cpp-python stars](https://img.shields.io/github/stars/abetlen/llama-cpp-python?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/abetlen/llama-cpp-python/stargazers)<br><sub>Python bindings for local inference</sub> | **[2](https://github.com/abetlen/llama-cpp-python/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed disk-cache reuse and context-capacity buffer sizing. [#2436](https://github.com/abetlen/llama-cpp-python/pull/2436) [#2423](https://github.com/abetlen/llama-cpp-python/pull/2423) |
| **[LightRAG](https://github.com/HKUDS/LightRAG)**<br>[![LightRAG stars](https://img.shields.io/github/stars/HKUDS/LightRAG?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/HKUDS/LightRAG/stargazers)<br><sub>Retrieval-augmented generation</sub> | **[32](https://github.com/HKUDS/LightRAG/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Improved retrieval evals, Ollama streaming retries, and graph export cleanup. [#5127](https://github.com/HKUDS/LightRAG/pull/5127) [#5137](https://github.com/HKUDS/LightRAG/pull/5137) [#5368](https://github.com/HKUDS/LightRAG/pull/5368) |
| **[Semantic Kernel](https://github.com/microsoft/semantic-kernel)**<br>[![Semantic Kernel stars](https://img.shields.io/github/stars/microsoft/semantic-kernel?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/microsoft/semantic-kernel/stargazers)<br><sub>Agent and AI orchestration SDK</sub> | **[1](https://github.com/microsoft/semantic-kernel/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed local process input handling during asynchronous step execution. [#14760](https://github.com/microsoft/semantic-kernel/pull/14760) |
| **[AgentField](https://github.com/Agent-Field/agentfield)**<br>[![AgentField stars](https://img.shields.io/github/stars/Agent-Field/agentfield?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/Agent-Field/agentfield/stargazers)<br><sub>Agent backend framework</sub> | **[28](https://github.com/Agent-Field/agentfield/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Added harness preflight and fixed cancellation cleanup, streaming errors, and memory value types. [#1069](https://github.com/Agent-Field/agentfield/pull/1069) [#1180](https://github.com/Agent-Field/agentfield/pull/1180) [#1203](https://github.com/Agent-Field/agentfield/pull/1203) [#1199](https://github.com/Agent-Field/agentfield/pull/1199) |
| **[Pipecat](https://github.com/pipecat-ai/pipecat)**<br>[![Pipecat stars](https://img.shields.io/github/stars/pipecat-ai/pipecat?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/pipecat-ai/pipecat/stargazers)<br><sub>Real-time voice and multimodal agents</sub> | **[3](https://github.com/pipecat-ai/pipecat/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed audio recording, speech segment limits, and image frame serialization. [#7194](https://github.com/pipecat-ai/pipecat/pull/7194) [#7193](https://github.com/pipecat-ai/pipecat/pull/7193) [#5880](https://github.com/pipecat-ai/pipecat/pull/5880) |
| **[ViMax](https://github.com/HKUDS/ViMax)**<br>[![ViMax stars](https://img.shields.io/github/stars/HKUDS/ViMax?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/HKUDS/ViMax/stargazers)<br><sub>Agentic video generation</sub> | **[6](https://github.com/HKUDS/ViMax/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Kept shots editable in large projects, caught missing scenes, and fixed camera planning. [#101](https://github.com/HKUDS/ViMax/pull/101) [#107](https://github.com/HKUDS/ViMax/pull/107) [#100](https://github.com/HKUDS/ViMax/pull/100) |
| **[DeepEval](https://github.com/confident-ai/deepeval)**<br>[![DeepEval stars](https://img.shields.io/github/stars/confident-ai/deepeval?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/confident-ai/deepeval/stargazers)<br><sub>LLM evaluation framework</sub> | **[1](https://github.com/confident-ai/deepeval/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Preserved existing dataset exports when serialization fails. [#3791](https://github.com/confident-ai/deepeval/pull/3791) |
| **[Opik](https://github.com/comet-ml/opik)**<br>[![Opik stars](https://img.shields.io/github/stars/comet-ml/opik?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/comet-ml/opik/stargazers)<br><sub>LLM evaluation and observability</sub> | **[1](https://github.com/comet-ml/opik/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Prevented the Python SDK from converting the same object twice on JSON fallback. [#9592](https://github.com/comet-ml/opik/pull/9592) |
| **[RTK](https://github.com/rtk-ai/rtk)**<br>[![RTK stars](https://img.shields.io/github/stars/rtk-ai/rtk?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/rtk-ai/rtk/stargazers)<br><sub>Token-efficient developer CLI</sub> | **[2](https://github.com/rtk-ai/rtk/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Avoided starting an unused proxy daemon and clarified Remote Control compatibility. [#5101](https://github.com/rtk-ai/rtk/pull/5101) [#5098](https://github.com/rtk-ai/rtk/pull/5098) |
| **[FastMCP](https://github.com/punkpeye/fastmcp)**<br>[![FastMCP stars](https://img.shields.io/github/stars/punkpeye/fastmcp?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/punkpeye/fastmcp/stargazers)<br><sub>TypeScript MCP server framework</sub> | **[28](https://github.com/punkpeye/fastmcp/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed tool discovery, OpenAPI argument encoding, and resource cancellation. [#706](https://github.com/punkpeye/fastmcp/pull/706) [#694](https://github.com/punkpeye/fastmcp/pull/694) [#698](https://github.com/punkpeye/fastmcp/pull/698) [#651](https://github.com/punkpeye/fastmcp/pull/651) |
| **[MCP Go](https://github.com/mark3labs/mcp-go)**<br>[![MCP Go stars](https://img.shields.io/github/stars/mark3labs/mcp-go?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/mark3labs/mcp-go/stargazers)<br><sub>Go SDK for MCP</sub> | **[7](https://github.com/mark3labs/mcp-go/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Aligned Go JSON tags and string options with MCP tool schemas. [#1333](https://github.com/mark3labs/mcp-go/pull/1333) [#1251](https://github.com/mark3labs/mcp-go/pull/1251) |
| **[MCPHub](https://github.com/samanhappy/mcphub)**<br>[![MCPHub stars](https://img.shields.io/github/stars/samanhappy/mcphub?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/samanhappy/mcphub/stargazers)<br><sub>MCP gateway and control plane</sub> | **[8](https://github.com/samanhappy/mcphub/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Kept servers alive during prompt requests and fixed OpenAPI references and query encoding. [#1921](https://github.com/samanhappy/mcphub/pull/1921) [#1814](https://github.com/samanhappy/mcphub/pull/1814) [#1845](https://github.com/samanhappy/mcphub/pull/1845) |
| **[DeepCode](https://github.com/HKUDS/DeepCode)**<br>[![DeepCode stars](https://img.shields.io/github/stars/HKUDS/DeepCode?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/HKUDS/DeepCode/stargazers)<br><sub>Research and coding agents</sub> | **[3](https://github.com/HKUDS/DeepCode/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Compared tool arguments when detecting Paper2Code loops. [#299](https://github.com/HKUDS/DeepCode/pull/299) Synchronized the Goal TUI test with an active turn. [#298](https://github.com/HKUDS/DeepCode/pull/298) |
| **[Agent Reach](https://github.com/Panniantong/Agent-Reach)**<br>[![Agent Reach stars](https://img.shields.io/github/stars/Panniantong/Agent-Reach?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/Panniantong/Agent-Reach/stargazers)<br><sub>Web access for agents</sub> | **[8](https://github.com/Panniantong/Agent-Reach/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Detected blocked Reddit reads and fixed Xueqiu quotes for US share classes and Shanghai funds. [#965](https://github.com/Panniantong/Agent-Reach/pull/965) [#945](https://github.com/Panniantong/Agent-Reach/pull/945) [#984](https://github.com/Panniantong/Agent-Reach/pull/984) |
| **[Cline](https://github.com/cline/cline)**<br>[![Cline stars](https://img.shields.io/github/stars/cline/cline?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/cline/cline/stargazers)<br><sub>AI coding agent</sub> | **[1](https://github.com/cline/cline/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Aligned CLI setup guidance with the pinned Bun version. [#15544](https://github.com/cline/cline/pull/15544) |
| **[DeepTutor](https://github.com/HKUDS/DeepTutor)**<br>[![DeepTutor stars](https://img.shields.io/github/stars/HKUDS/DeepTutor?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/HKUDS/DeepTutor/stargazers)<br><sub>AI learning and research platform</sub> | **[8](https://github.com/HKUDS/DeepTutor/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed stream timeouts for research reports and validation of memory operations. [#3458](https://github.com/HKUDS/DeepTutor/pull/3458) [#2642](https://github.com/HKUDS/DeepTutor/pull/2642) |
| **[Vibe-Trading](https://github.com/HKUDS/Vibe-Trading)**<br>[![Vibe-Trading stars](https://img.shields.io/github/stars/HKUDS/Vibe-Trading?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/HKUDS/Vibe-Trading/stargazers)<br><sub>AI trading agent</sub> | **[5](https://github.com/HKUDS/Vibe-Trading/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed final-answer retry, document-number grounding, and options-volatility annualization. [#2136](https://github.com/HKUDS/Vibe-Trading/pull/2136) [#2135](https://github.com/HKUDS/Vibe-Trading/pull/2135) [#1753](https://github.com/HKUDS/Vibe-Trading/pull/1753) |
| **[Crush](https://github.com/charmbracelet/crush)**<br>[![Crush stars](https://img.shields.io/github/stars/charmbracelet/crush?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/charmbracelet/crush/stargazers)<br><sub>Terminal-based AI coding agent</sub> | **[3](https://github.com/charmbracelet/crush/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Kept browser-launcher output from overwriting the terminal UI. [#4235](https://github.com/charmbracelet/crush/pull/4235) |
| **[Haystack](https://github.com/deepset-ai/haystack)**<br>[![Haystack stars](https://img.shields.io/github/stars/deepset-ai/haystack?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/deepset-ai/haystack/stargazers)<br><sub>LLM and RAG orchestration framework</sub> | **[3](https://github.com/deepset-ai/haystack/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed pipeline input isolation, concurrent BM25 updates, and snapshot restoration. [#13619](https://github.com/deepset-ai/haystack/pull/13619) [#13674](https://github.com/deepset-ai/haystack/pull/13674) [#13696](https://github.com/deepset-ai/haystack/pull/13696) |
| **[RAG-Anything](https://github.com/HKUDS/RAG-Anything)**<br>[![RAG-Anything stars](https://img.shields.io/github/stars/HKUDS/RAG-Anything?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/HKUDS/RAG-Anything/stargazers)<br><sub>Multimodal RAG framework</sub> | **[7](https://github.com/HKUDS/RAG-Anything/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed multimodal ingestion retries, missing-media cache recovery, and image paths. [#470](https://github.com/HKUDS/RAG-Anything/pull/470) [#472](https://github.com/HKUDS/RAG-Anything/pull/472) [#464](https://github.com/HKUDS/RAG-Anything/pull/464) |
| **[LLM](https://github.com/simonw/llm)**<br>[![LLM stars](https://img.shields.io/github/stars/simonw/llm?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/simonw/llm/stargazers)<br><sub>LLM command-line tool and Python library</sub> | **[5](https://github.com/simonw/llm/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed endpoint additions corrupting flow-style YAML lists. [#1845](https://github.com/simonw/llm/pull/1845) |
| **[MCP-Use](https://github.com/mcp-use/mcp-use)**<br>[![MCP-Use stars](https://img.shields.io/github/stars/mcp-use/mcp-use?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/mcp-use/mcp-use/stargazers)<br><sub>MCP application framework</sub> | **[1](https://github.com/mcp-use/mcp-use/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Fixed UTF-8 decoding of MCP App HTML for Chinese text and emoji. [#2632](https://github.com/mcp-use/mcp-use/pull/2632) |
| **[gogcli](https://github.com/openclaw/gogcli)**<br>[![gogcli stars](https://img.shields.io/github/stars/openclaw/gogcli?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/openclaw/gogcli/stargazers)<br><sub>Google Workspace CLI</sub> | **[1](https://github.com/openclaw/gogcli/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Rejected invalid Calendar time windows before querying events. [#1298](https://github.com/openclaw/gogcli/pull/1298) |
| **[AxonHub](https://github.com/looplj/axonhub)**<br>[![AxonHub stars](https://img.shields.io/github/stars/looplj/axonhub?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/looplj/axonhub/stargazers)<br><sub>LLM API gateway</sub> | **[15](https://github.com/looplj/axonhub/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Added array-wildcard field deletion and fixed Gemini thought summaries and tool-call ordering. [#2824](https://github.com/looplj/axonhub/pull/2824) [#2831](https://github.com/looplj/axonhub/pull/2831) [#2633](https://github.com/looplj/axonhub/pull/2633) |
| **[Basic Memory](https://github.com/basicmachines-co/basic-memory)**<br>[![Basic Memory stars](https://img.shields.io/github/stars/basicmachines-co/basic-memory?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/basicmachines-co/basic-memory/stargazers)<br><sub>AI memory and knowledge base</sub> | **[2](https://github.com/basicmachines-co/basic-memory/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Synced relation embeddings after resolution and corrected invalid-locator errors. [#1884](https://github.com/basicmachines-co/basic-memory/pull/1884) [#1885](https://github.com/basicmachines-co/basic-memory/pull/1885) |
| **[OpenLIT](https://github.com/openlit/openlit)**<br>[![OpenLIT stars](https://img.shields.io/github/stars/openlit/openlit?style=flat&label=%E2%98%85&color=496e64&cacheSeconds=3600)](https://github.com/openlit/openlit/stargazers)<br><sub>Agent observability and evaluation</sub> | **[1](https://github.com/openlit/openlit/pulls?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man)** | Added OpenCode lifecycle, token and cost telemetry. [#1591](https://github.com/openlit/openlit/pull/1591) |

<details>
<summary>View all 197 merged PRs across 38 projects</summary>
<p>PR counts and project order checked on 2026-12-23. Project order is curated by ecosystem impact, relevance, and contribution; star badges update automatically.</p>
<p><strong><a href="https://github.com/huggingface/transformers">Transformers</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/huggingface/transformers/pull/50616">#50616</a> — Forwarded audio options correctly in the Qwen3 Omni processor.</li>
</ul>
<p><strong><a href="https://github.com/huggingface/tokenizers">Tokenizers</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/huggingface/tokenizers/pull/2855">#2855</a> — Documented word boundaries for added tokens and their effect on WordLevel tokenization.</li>
</ul>
<p><strong><a href="https://github.com/huggingface/sentence-transformers">Sentence Transformers</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/huggingface/sentence-transformers/pull/4356">#4356</a> — Prevented concurrent inference calls from sharing a process pool.</li>
</ul>
<p><strong><a href="https://github.com/huggingface/huggingface_hub">Hugging Face Hub</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/huggingface/huggingface_hub/pull/5351">#5351</a> — Honored force_download when repository metadata cannot be fetched.</li>
</ul>
<p><strong><a href="https://github.com/pytorch/rl">TorchRL</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/pytorch/rl/pull/4856">#4856</a> — Fixed the Pendulum quickstart by building the observation vector expected by the policy.</li>
</ul>
<p><strong><a href="https://github.com/qdrant/fastembed">FastEmbed</a> · 2 merged</strong></p>
<ul>
<li><a href="https://github.com/qdrant/fastembed/pull/911">#911</a> — Accounted for EXIF orientation when sizing JPEG draft decoding.</li>
<li><a href="https://github.com/qdrant/fastembed/pull/881">#881</a> — Merged colliding miniCOIL sparse indices and their weights.</li>
</ul>
<p><strong><a href="https://github.com/abetlen/llama-cpp-python">llama-cpp-python</a> · 2 merged</strong></p>
<ul>
<li><a href="https://github.com/abetlen/llama-cpp-python/pull/2436">#2436</a> — Sized Python buffers to the actual native context capacity.</li>
<li><a href="https://github.com/abetlen/llama-cpp-python/pull/2423">#2423</a> — Kept disk-cache entries available after lookup.</li>
</ul>
<p><strong><a href="https://github.com/HKUDS/LightRAG">LightRAG</a> · 32 merged</strong></p>
<ul>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5473">#5473</a> — Excluded hidden text when extracting legacy RTF documents.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5368">#5368</a> — Cleaned up incomplete graph export and diff files after output failures.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5332">#5332</a> — Corrected the asynchronous document insertion examples in the Core guide.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5264">#5264</a> — Reported empty JSON responses as API errors.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5210">#5210</a> — Rejected non-boolean document cleanup flags before sending a request.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5175">#5175</a> — Preserved chart titles in legacy PowerPoint extraction.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5170">#5170</a> — Preserved earlier batch upload results when an error response could not be decoded.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5154">#5154</a> — Preserved structured API errors when using a caller-supplied aiohttp session.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5149">#5149</a> — Clarified which CLI options apply to query and retrieve.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5137">#5137</a> — Applied Ollama retry handling before the first streaming chunk.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5131">#5131</a> — Stopped Kubernetes installers when the LightRAG rollout fails.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5129">#5129</a> — Protected evaluation inputs from being overwritten by comparison output.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5127">#5127</a> — Validated offline retrieval expectations before computing metrics.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5098">#5098</a> — Reported closed standard input as a CLI input error.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5092">#5092</a> — Rejected negative MCP pipeline history counts before fetching status.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5088">#5088</a> — Rejected base URLs with query or fragment delimiters.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5085">#5085</a> — Validated required evaluation dataset fields before querying.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5069">#5069</a> — Checked file readability before batch uploads.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5027">#5027</a> — Rejected non-finite polling intervals and timeouts.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/5021">#5021</a> — Preserved non-blank query response-type whitespace.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4927">#4927</a> — Stopped Markdown pipe tables before adjacent code fences.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4784">#4784</a> — Handled non-object JSON responses from reranking providers.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4073">#4073</a> — Avoided mutating caller-owned chunker configuration.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4281">#4281</a> — Preserved whitespace and incremental UTF-8 text in LoLLMs streams.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4427">#4427</a> — Closed Zhipu SDK clients after chat and embedding calls, including retries and cancellation.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4405">#4405</a> — Rejected invalid paragraph-chunk sidecar content with actionable error locations.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4404">#4404</a> — Avoided multiplying Anthropic SDK retry attempts.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4402">#4402</a> — Honored direct list levels when Word numbering IDs are inherited.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4338">#4338</a> — Rejected blocked queue submissions when shutdown begins.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4333">#4333</a> — Cancelled in-flight queue calls when their callers abandon them.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4354">#4354</a> — Detected JPEG dimensions beyond large metadata segments.</li>
<li><a href="https://github.com/HKUDS/LightRAG/pull/4334">#4334</a> — Kept the Redis eviction-policy guard active after rejected startup.</li>
</ul>
<p><strong><a href="https://github.com/microsoft/semantic-kernel">Semantic Kernel</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/microsoft/semantic-kernel/pull/14760">#14760</a> — Fixed local process input handling during asynchronous step execution.</li>
</ul>
<p><strong><a href="https://github.com/Agent-Field/agentfield">AgentField</a> · 28 merged</strong></p>
<ul>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1209">#1209</a> — Preserved component identities across concurrent registrations.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1203">#1203</a> — Preserved Go streaming read errors after delivering buffered events.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1200">#1200</a> — Decoded URL escapes in inline base64 media before validation.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1199">#1199</a> — Preserved stored JSON value types in Python memory reads.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1198">#1198</a> — Enforced the total timeout while waiting for approval.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1197">#1197</a> — Parsed data fields correctly in Go SDK SSE events.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1192">#1192</a> — Honored the scope in legacy vector-delete request bodies.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1189">#1189</a> — Kept TypeScript memory scope IDs attached to their own scopes.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1186">#1186</a> — Kept AI prompt augmentation from mutating caller history.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1180">#1180</a> — Finished harness cleanup before propagating cancellation.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1163">#1163</a> — Counted only pauses occurring during each polling wait when calculating its timeout.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1151">#1151</a> — Preserved declared boolean defaults in Python agent CLI calls.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1148">#1148</a> — Preserved valid JSONL events containing Unicode separators in harness CLI output.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1145">#1145</a> — Retained memory event subscription filters across automatic reconnects.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1142">#1142</a> — Stopped memory-event reconnects and discarded in-flight connections during shutdown.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1141">#1141</a> — Formatted Go packages without recursively processing the same files twice.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1140">#1140</a> — Drained accepted MCP work between tests to isolate shared concurrency state.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1137">#1137</a> — URL-encoded memory subscription filters to preserve special characters.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1129">#1129</a> — Respected numeric Retry-After hints as minimum wait times.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1136">#1136</a> — Matched memory subscription keys literally, including regex characters.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1109">#1109</a> — Stopped retries for permanent execution-status callback failures.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1106">#1106</a> — Fixed missing-key detection in memory.exists() while preserving stored falsy values.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1105">#1105</a> — Reported provider-confirmed zero cost as known instead of unknown.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1100">#1100</a> — Made unrecognized async environment flags fall back to the actual class defaults.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1082">#1082</a> — Aligned AGENTFIELD_ASYNC boolean parsing with the repository's environment-variable conventions.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1078">#1078</a> — Prevented rate-limiter jitter from changing the global random state.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1072">#1072</a> — Skipped schema output directories when harness runs do not use a schema.</li>
<li><a href="https://github.com/Agent-Field/agentfield/pull/1069">#1069</a> — Added provider availability checks before TypeScript agent harness runs.</li>
</ul>
<p><strong><a href="https://github.com/pipecat-ai/pipecat">Pipecat</a> · 3 merged</strong></p>
<ul>
<li><a href="https://github.com/pipecat-ai/pipecat/pull/7193">#7193</a> — Capped pre-speech audio when a segment starts.</li>
<li><a href="https://github.com/pipecat-ai/pipecat/pull/5880">#5880</a> — Preserved image frame dimensions across worker buses.</li>
<li><a href="https://github.com/pipecat-ai/pipecat/pull/7194">#7194</a> — Downmixed stereo bot audio when recording separate tracks.</li>
</ul>
<p><strong><a href="https://github.com/HKUDS/ViMax">ViMax</a> · 6 merged</strong></p>
<ul>
<li><a href="https://github.com/HKUDS/ViMax/pull/101">#101</a> — Kept editing and regeneration available for storyboard shots after the web UI reached its 400-file limit.</li>
<li><a href="https://github.com/HKUDS/ViMax/pull/107">#107</a> — Blocked Idea2Video rendering when any scene in the script was missing from the plan.</li>
<li><a href="https://github.com/HKUDS/ViMax/pull/104">#104</a> — Kept the project aspect ratio fixed after Code to Video renders.</li>
<li><a href="https://github.com/HKUDS/ViMax/pull/100">#100</a> — Prevented circular waiting between camera frames and shots.</li>
<li><a href="https://github.com/HKUDS/ViMax/pull/99">#99</a> — Prevented interrupted downloads from leaving partial media files or overwriting complete shots.</li>
<li><a href="https://github.com/HKUDS/ViMax/pull/98">#98</a> — Preserved quoted storyboard text when repairing trailing JSON commas.</li>
</ul>
<p><strong><a href="https://github.com/confident-ai/deepeval">DeepEval</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/confident-ai/deepeval/pull/3791">#3791</a> — Preserved existing dataset exports when serialization fails.</li>
</ul>
<p><strong><a href="https://github.com/comet-ml/opik">Opik</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/comet-ml/opik/pull/9592">#9592</a> — Reused successful JSON conversions when the Python SDK fell back to the standard encoder.</li>
</ul>
<p><strong><a href="https://github.com/rtk-ai/rtk">RTK</a> · 2 merged</strong></p>
<ul>
<li><a href="https://github.com/rtk-ai/rtk/pull/5101">#5101</a> — Skipped starting an unused RTK daemon when an alternate agent route is already configured.</li>
<li><a href="https://github.com/rtk-ai/rtk/pull/5098">#5098</a> — Explained Claude Code Remote Control compatibility and recovery in proxy setup.</li>
</ul>
<p><strong><a href="https://github.com/punkpeye/fastmcp">FastMCP</a> · 28 merged</strong></p>
<ul>
<li><a href="https://github.com/punkpeye/fastmcp/pull/706">#706</a> — Listed tools whose JSON Schema allows objects alongside other types.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/700">#700</a> — Validated tool names before starting the CLI inspector.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/698">#698</a> — Encoded space-delimited OpenAPI query arrays correctly.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/694">#694</a> — Serialized exploded form objects as separate fields.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/669">#669</a> — Kept OpenAPI GETs callable as tools when parameters cannot be represented in URI templates.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/660">#660</a> — Used OpenAPI operation descriptions when summaries are absent.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/659">#659</a> — Fixed the undefined URL in the tool logging example.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/658">#658</a> — Preserved pattern-based properties in OpenAPI JSON bodies.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/655">#655</a> — Identified invalid property names in schema error paths.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/651">#651</a> — Cancelled upstream HTTP calls when MCP resource reads were interrupted.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/649">#649</a> — Included unevaluated property names in validation error paths.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/648">#648</a> — Ended pending readiness waits when a session closed.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/646">#646</a> — Preserved metadata from prompt loaders.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/645">#645</a> — Forwarded previously resolved arguments to completion callbacks.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/643">#643</a> — Sent empty required form bodies with the correct media type.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/640">#640</a> — Preserved schema dependencies in advertised tool input schemas.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/558">#558</a> — Preserved binary bytes in OpenAPI resource responses.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/552">#552</a> — Kept surviving sessions synchronized with registration changes.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/537">#537</a> — Rejected malformed prompt argument maps in EdgeFastMCP.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/536">#536</a> — Added bodyless HEAD support to generated OpenAPI tools.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/496">#496</a> — Encoded OpenAPI path array items separately while preserving comma separators.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/485">#485</a> — Fixed draft-2019-09 validation in jsonSchemaAdapter.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/478">#478</a> — Kept the last duplicate resource template in a registration batch.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/477">#477</a> — Kept the last duplicate tool definition so listings match calls.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/476">#476</a> — Replaced duplicate resources by URI so reads, embedding and removal agree.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/442">#442</a> — Sent an empty JSON object for required request bodies when no properties are supplied.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/434">#434</a> — Closed framework-owned stdio sessions and transports on stop, including cancellation and setup-failure cleanup.</li>
<li><a href="https://github.com/punkpeye/fastmcp/pull/433">#433</a> — Added OpenAPI simple-style serialization for flat object path parameters.</li>
</ul>
<p><strong><a href="https://github.com/mark3labs/mcp-go">MCP Go</a> · 7 merged</strong></p>
<ul>
<li><a href="https://github.com/mark3labs/mcp-go/pull/1333">#1333</a> — Aligned struct schema field names with Go JSON tag validation.</li>
<li><a href="https://github.com/mark3labs/mcp-go/pull/1341">#1341</a> — Used current decoded tool arguments for getters, binding, and serialization.</li>
<li><a href="https://github.com/mark3labs/mcp-go/pull/1308">#1308</a> — Preserved MCP header bindings beside boolean schema properties.</li>
<li><a href="https://github.com/mark3labs/mcp-go/pull/1279">#1279</a> — Handled SSE fields without a colon.</li>
<li><a href="https://github.com/mark3labs/mcp-go/pull/1251">#1251</a> — Honored JSON string options in struct schemas.</li>
<li><a href="https://github.com/mark3labs/mcp-go/pull/1248">#1248</a> — Rejected unmatched resource-template variables before handler selection.</li>
<li><a href="https://github.com/mark3labs/mcp-go/pull/1246">#1246</a> — Rejected malformed JSON before saving schema caches.</li>
</ul>
<p><strong><a href="https://github.com/samanhappy/mcphub">MCPHub</a> · 8 merged</strong></p>
<ul>
<li><a href="https://github.com/samanhappy/mcphub/pull/1921">#1921</a> — Kept on-demand MCP servers running while prompts/get requests were in flight.</li>
<li><a href="https://github.com/samanhappy/mcphub/pull/1861">#1861</a> — Returned valid JSON for server and group changes with the CLI JSON flag.</li>
<li><a href="https://github.com/samanhappy/mcphub/pull/1845">#1845</a> — Honored non-exploded form query arrays in OpenAPI requests.</li>
<li><a href="https://github.com/samanhappy/mcphub/pull/1814">#1814</a> — Resolved escaped definition names when exporting OpenAPI schemas.</li>
<li><a href="https://github.com/samanhappy/mcphub/pull/1789">#1789</a> — Rejected an empty JSON argument flag before calling an MCP tool.</li>
<li><a href="https://github.com/samanhappy/mcphub/pull/1392">#1392</a> — Parsed complete numeric tool parameters instead of accepting truncated prefixes.</li>
<li><a href="https://github.com/samanhappy/mcphub/pull/1315">#1315</a> — Matched both Windows and POSIX paths in the jose test transform so affected suites can load.</li>
<li><a href="https://github.com/samanhappy/mcphub/pull/1314">#1314</a> — Fixed MCPB installation on Windows by keeping the rename destination absent before moving the extracted bundle.</li>
</ul>
<p><strong><a href="https://github.com/HKUDS/DeepCode">DeepCode</a> · 3 merged</strong></p>
<ul>
<li><a href="https://github.com/HKUDS/DeepCode/pull/299">#299</a> — Compared tool arguments when detecting Paper2Code loops.</li>
<li><a href="https://github.com/HKUDS/DeepCode/pull/298">#298</a> — Synchronized the Goal TUI test with an active turn.</li>
<li><a href="https://github.com/HKUDS/DeepCode/pull/286">#286</a> — Omitted unsupported temperature for always-reasoning models.</li>
</ul>
<p><strong><a href="https://github.com/flet-dev/flet">Flet</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/flet-dev/flet/pull/7065">#7065</a> — Released retained responses after client method calls were cancelled.</li>
</ul>
<p><strong><a href="https://github.com/Panniantong/Agent-Reach">Agent Reach</a> · 8 merged</strong></p>
<ul>
<li><a href="https://github.com/Panniantong/Agent-Reach/pull/984">#984</a> — Routed Shanghai fund quotes to the correct exchange for bare six-digit symbols.</li>
<li><a href="https://github.com/Panniantong/Agent-Reach/pull/965">#965</a> — Stopped treating Reddit network block pages as successful reads.</li>
<li><a href="https://github.com/Panniantong/Agent-Reach/pull/945">#945</a> — Preserved US share class suffixes such as the .B in BRK.B in Xueqiu quotes and search results.</li>
<li><a href="https://github.com/Panniantong/Agent-Reach/pull/925">#925</a> — Used UTF-8 for interactive login child processes, preserving QR prompts on GBK consoles.</li>
<li><a href="https://github.com/Panniantong/Agent-Reach/pull/924">#924</a> — Routed bare 920-series stock symbols to the Beijing exchange.</li>
<li><a href="https://github.com/Panniantong/Agent-Reach/pull/916">#916</a> — Avoided repeating public-web requests after an unsuccessful public-first route.</li>
<li><a href="https://github.com/Panniantong/Agent-Reach/pull/902">#902</a> — Retried V2EX TLS timeouts with the bounded curl fallback.</li>
<li><a href="https://github.com/Panniantong/Agent-Reach/pull/879">#879</a> — Prevented unavailable browser bridges from producing misleading empty session snapshots, with setup guidance.</li>
</ul>
<p><strong><a href="https://github.com/cline/cline">Cline</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/cline/cline/pull/15544">#15544</a> — Corrected the CLI development guide to reference the repository-pinned Bun version.</li>
</ul>
<p><strong><a href="https://github.com/HKUDS/DeepTutor">DeepTutor</a> · 8 merged</strong></p>
<ul>
<li><a href="https://github.com/HKUDS/DeepTutor/pull/3458">#3458</a> — Applied the configured stream idle timeout while generating research report prose.</li>
<li><a href="https://github.com/HKUDS/DeepTutor/pull/2642">#2642</a> — Rejected multiline memory operations before they could corrupt stored entries.</li>
<li><a href="https://github.com/HKUDS/DeepTutor/pull/2630">#2630</a> — Added idle timeouts to stalled labeled-step model streams and closed acquired streams.</li>
<li><a href="https://github.com/HKUDS/DeepTutor/pull/2379">#2379</a> — Reported unsupported source-only RAG scope instead of silently dropping it.</li>
<li><a href="https://github.com/HKUDS/DeepTutor/pull/2336">#2336</a> — Preserved dotted identifiers in BM25 retrieval and refreshed incompatible caches.</li>
<li><a href="https://github.com/HKUDS/DeepTutor/pull/2288">#2288</a> — Kept composer tray menus visible and interactive above the input card.</li>
<li><a href="https://github.com/HKUDS/DeepTutor/pull/2042">#2042</a> — Bounded latest-message queries instead of fetching the full session history.</li>
<li><a href="https://github.com/HKUDS/DeepTutor/pull/1588">#1588</a> — Recognized vision support in Gemini model IDs with a models/ prefix.</li>
</ul>
<p><strong><a href="https://github.com/CopilotKit/CopilotKit">CopilotKit</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/CopilotKit/CopilotKit/pull/7341">#7341</a> — Enforced base-path segment boundaries in single-route runtime matching.</li>
</ul>
<p><strong><a href="https://github.com/HKUDS/Vibe-Trading">Vibe-Trading</a> · 5 merged</strong></p>
<ul>
<li><a href="https://github.com/HKUDS/Vibe-Trading/pull/2138">#2138</a> — Clarified A-share data-source installation and the automatic fallback chain.</li>
<li><a href="https://github.com/HKUDS/Vibe-Trading/pull/2136">#2136</a> — Gave a withheld tool-markup answer one bounded text-only retry after the iteration cap.</li>
<li><a href="https://github.com/HKUDS/Vibe-Trading/pull/2135">#2135</a> — Preserved comma-grouped document integers as measured grounding evidence.</li>
<li><a href="https://github.com/HKUDS/Vibe-Trading/pull/1766">#1766</a> — Corrected Futu journal format detection so generic column aliases do not silently zero out fills.</li>
<li><a href="https://github.com/HKUDS/Vibe-Trading/pull/1753">#1753</a> — Annualized options-pricing volatility using the backtest's actual bar cadence.</li>
</ul>
<p><strong><a href="https://github.com/assafelovic/gpt-researcher">GPT Researcher</a> · 2 merged</strong></p>
<ul>
<li><a href="https://github.com/assafelovic/gpt-researcher/pull/2105">#2105</a> — Fell back when retriever content became blank after normalization.</li>
<li><a href="https://github.com/assafelovic/gpt-researcher/pull/2104">#2104</a> — Preserved complementary web-research context when combining sources.</li>
</ul>
<p><strong><a href="https://github.com/charmbracelet/crush">Crush</a> · 3 merged</strong></p>
<ul>
<li><a href="https://github.com/charmbracelet/crush/pull/4321">#4321</a> — Aligned plan card borders with terminal cell widths.</li>
<li><a href="https://github.com/charmbracelet/crush/pull/4228">#4228</a> — Preserved CRLF lines in bang-mode output without breaking carriage-return progress updates.</li>
<li><a href="https://github.com/charmbracelet/crush/pull/4235">#4235</a> — Kept browser-launcher output from overwriting the terminal UI.</li>
</ul>
<p><strong><a href="https://github.com/deepset-ai/haystack">Haystack</a> · 3 merged</strong></p>
<ul>
<li><a href="https://github.com/deepset-ai/haystack/pull/13696">#13696</a> — Restored shared in-memory document stores to exact saved snapshots.</li>
<li><a href="https://github.com/deepset-ai/haystack/pull/13674">#13674</a> — Kept in-memory BM25 statistics consistent during concurrent mutations.</li>
<li><a href="https://github.com/deepset-ai/haystack/pull/13619">#13619</a> — Preserved caller input dictionaries across pipeline runs and streams.</li>
</ul>
<p><strong><a href="https://github.com/HKUDS/RAG-Anything">RAG-Anything</a> · 7 merged</strong></p>
<ul>
<li><a href="https://github.com/HKUDS/RAG-Anything/pull/478">#478</a> — Avoided creating output directories during batch dry runs.</li>
<li><a href="https://github.com/HKUDS/RAG-Anything/pull/477">#477</a> — Recognized UTF-32 byte order marks before UTF-16.</li>
<li><a href="https://github.com/HKUDS/RAG-Anything/pull/472">#472</a> — Reparsed cached documents when referenced media files were missing.</li>
<li><a href="https://github.com/HKUDS/RAG-Anything/pull/470">#470</a> — Kept failed multimodal ingestion retryable instead of marking it complete.</li>
<li><a href="https://github.com/HKUDS/RAG-Anything/pull/464">#464</a> — Preserved escaped and spaced image paths in retrieved context.</li>
<li><a href="https://github.com/HKUDS/RAG-Anything/pull/460">#460</a> — Prevented spaced image filenames from being truncated during retrieval.</li>
<li><a href="https://github.com/HKUDS/RAG-Anything/pull/458">#458</a> — Documented how to handle tables spanning PDF pages.</li>
</ul>
<p><strong><a href="https://github.com/The-PR-Agent/pr-agent">PR-Agent</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/The-PR-Agent/pr-agent/pull/3639">#3639</a> — Created a missing changelog file when publishing generated updates.</li>
</ul>
<p><strong><a href="https://github.com/simonw/llm">LLM</a> · 5 merged</strong></p>
<ul>
<li><a href="https://github.com/simonw/llm/pull/1867">#1867</a> — Kept batch embeddings correct when IDs exchange content.</li>
<li><a href="https://github.com/simonw/llm/pull/1861">#1861</a> — Reported nested validation errors without a traceback.</li>
<li><a href="https://github.com/simonw/llm/pull/1850">#1850</a> — Serialized YAML dates and timestamps in endpoint-list JSON output.</li>
<li><a href="https://github.com/simonw/llm/pull/1857">#1857</a> — Supported pipe and process-substitution paths for CLI attachments.</li>
<li><a href="https://github.com/simonw/llm/pull/1845">#1845</a> — Fixed invalid endpoint configuration when adding an item to a flow-style YAML list.</li>
</ul>
<p><strong><a href="https://github.com/mcp-use/mcp-use">MCP-Use</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/mcp-use/mcp-use/pull/2632">#2632</a> — Decoded MCP App HTML blobs as UTF-8 so Chinese text and emoji render correctly.</li>
</ul>
<p><strong><a href="https://github.com/openclaw/gogcli">gogcli</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/openclaw/gogcli/pull/1298">#1298</a> — Rejected invalid Calendar time windows before querying events.</li>
</ul>
<p><strong><a href="https://github.com/looplj/axonhub">AxonHub</a> · 15 merged</strong></p>
<ul>
<li><a href="https://github.com/looplj/axonhub/pull/2831">#2831</a> — Preserved multipart Gemini thought summaries in response conversion.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2830">#2830</a> — Preserved dashboard helpers during GraphQL code generation.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2824">#2824</a> — Added wildcard paths for deleting fields across request-body arrays, including nested arrays.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2634">#2634</a> — Recognized message audio as response content, preventing unnecessary empty-response retries.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2633">#2633</a> — Kept tool outputs adjacent to their calls when converting Responses API input.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2572">#2572</a> — Placed aggregated citations in the top-level response field without leaking transformer metadata.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2561">#2561</a> — Preserved refusal, audio, logprobs, and reasoning when aggregating chat streams.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2519">#2519</a> — Preserved allowed-tool restrictions across Chat Completions routes.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2517">#2517</a> — Kept the template popover scrollable inside the profiles dialog.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2501">#2501</a> — Preserved the User-Agent required by providers on outbound requests.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2499">#2499</a> — Used the inbound request body when applying set_if_absent overrides.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2484">#2484</a> — Corrected embedded fixture paths for the filesystem API.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2423">#2423</a> — Preserved DeepSeek native web-search tools in Anthropic request handling.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2414">#2414</a> — Mapped reasoning_effort: none to Bailian's thinking-disable option.</li>
<li><a href="https://github.com/looplj/axonhub/pull/2370">#2370</a> — Accepted application/json for image-edit requests in passthrough mode.</li>
</ul>
<p><strong><a href="https://github.com/basicmachines-co/basic-memory">Basic Memory</a> · 2 merged</strong></p>
<ul>
<li><a href="https://github.com/basicmachines-co/basic-memory/pull/1884">#1884</a> — Refreshed relation embeddings after forward-reference resolution.</li>
<li><a href="https://github.com/basicmachines-co/basic-memory/pull/1885">#1885</a> — Returned 400 for malformed memory-context locators instead of a server error.</li>
</ul>
<p><strong><a href="https://github.com/jhaizhou-ops/S2Arm">S2Arm</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/jhaizhou-ops/S2Arm/pull/596">#596</a> — Updated contributor guidance to match local Xcode selection and capability checks.</li>
</ul>
<p><strong><a href="https://github.com/openlit/openlit">OpenLIT</a> · 1 merged</strong></p>
<ul>
<li><a href="https://github.com/openlit/openlit/pull/1591">#1591</a> — Added OpenCode integration with lifecycle telemetry, token/cost accounting, and bounded non-blocking event delivery.</li>
</ul>
<p><strong><a href="https://github.com/1firecracker/Agent-For-Exam">Agent-For-Exam</a> · 2 merged</strong></p>
<ul>
<li><a href="https://github.com/1firecracker/Agent-For-Exam/pull/15">#15</a> — Applied global styles to teleported settings dialogs on mobile.</li>
<li><a href="https://github.com/1firecracker/Agent-For-Exam/pull/14">#14</a> — Adapted the LLM settings dialog and PPT touch controls for Android.</li>
</ul>
<p><a href="https://github.com/search?q=is%3Apr+is%3Amerged+author%3Aremote-controlled-man+-user%3Aremote-controlled-man&amp;type=pullrequests">View the full history on GitHub →</a></p>
</details>
