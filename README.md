# 🥉 Gemma 4 Developer Agent

\<p align="center">
&#x20; \<strong>A Kaggle competition project building a code-focused AI agent powered by Gemma 4.\</strong>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Kaggle-Bronze%20Medal-CD7F32?style=for-the-badge&logo=kaggle&logoColor=white](https://img.shields.io/badge/Kaggle-Bronze%20Medal-CD7F32?style=for-the-badge\&logo=kaggle\&logoColor=white)" alt="Bronze Medal"/>
&#x20; \<img src="[https://img.shields.io/badge/Rank-538%20%2F%207142-blue?style=for-the-badge](https://img.shields.io/badge/Rank-538%20%2F%207142-blue?style=for-the-badge)" alt="Competition Rank"/>
&#x20; \<img src="[https://img.shields.io/badge/Model-Gemma%204-4285F4?style=for-the-badge](https://img.shields.io/badge/Model-Gemma%204-4285F4?style=for-the-badge)" alt="Gemma 4"/>
\</p>

---

## 🏆 Competition Achievement

\<p align="center">
&#x20; \<strong>🥉 Bronze Medal\</strong>\<br/>
&#x20; \<span>538th place out of 7,142 teams\</span>\<br/>
&#x20; \<strong>Top 7.5% of participants\</strong>
\</p>

This project was developed for the **Gemma 4 Developer Agent** Kaggle competition. The goal was to configure and package a code-oriented AI agent using the provided competition environment and starter submission.

## 📌 Project Overview

The submission uses Google's Gemma 4 model in an agent-based workflow designed to interact with a codebase through a set of development tools.

The project focuses on:

- Configuring the agent and its model.
- Defining generation and reasoning settings.
- Enabling tools for code exploration and modification.
- Setting evaluation limits and execution parameters.
- Packaging the submission in the format required by the competition.

## 🧠 Model & Configuration

| Component             | Configuration                 |
| --------------------- | ----------------------------- |
| Model                 | `gemma-4-31b-it-qat-w4a16-ct` |
| Adapter               | `main_lora`                   |
| Temperature           | `0.2`                         |
| Top-p                 | `0.95`                        |
| Maximum output tokens | `8192`                        |
| Thinking budget       | `4096`                        |

## 🛠️ Agent Capabilities

The agent is configured with tools that support interaction with a software repository.

| Tool                  | Purpose                         |
| --------------------- | ------------------------------- |
| `run_command`         | Execute terminal commands       |
| `read_file`           | Read source files               |
| `edit_file`           | Modify existing files           |
| `write_file`          | Create or write files           |
| `get_status`          | Inspect the current task status |
| `submit_patch`        | Submit a proposed code patch    |
| `get_code_neighbors`  | Explore related code            |
| `search_similar_code` | Find similar code patterns      |
| `get_code_subgraph`   | Explore code relationships      |

## ⚙️ Evaluation Settings

The agent was configured with the following execution limits:

```yaml
evaluation:
  timeout_seconds: 240
  max_tool_calls: 28
  max_time_minutes: 8
  max_turns: 80
```

## 📂 Project Structure

The submission package contains the agent configuration, prompts, evaluation settings, and adapter assets.

```text
submission/
├── agent.yaml
├── eval_config.yaml
├── configs/
│   └── sampling.yaml
├── prompts/
│   ├── system.md
│   └── analyzer.md
├── sub_agents/
│   └── code_analyzer.yaml
└── adapters/
    ├── main_lora/
    └── tool_lora/
```

## 🚀 Implementation Workflow

The Kaggle notebook follows this workflow:

1. **Environment setup** — Access the competition environment and download the provided files.
2. **Starter submission inspection** — Review the supplied agent configuration, prompts, and adapter assets.
3. **Agent configuration** — Customize the root agent configuration and enable the required development tools.
4. **Generation settings** — Configure temperature, top-p, output length, and thinking budget.
5. **Evaluation configuration** — Set execution limits for tool calls, turns, and runtime.
6. **Submission packaging** — Assemble the submission directory and create the ZIP archive for competition submission.

## 📊 Final Result

\<p align="center">   \<img src="[https://img.shields.io/badge/Final%20Rank-538th-gold?style=for-the-badge](https://img.shields.io/badge/Final%20Rank-538th-gold?style=for-the-badge)" alt="Final Rank"/> \</p>

| Metric                 |              Result |
| ---------------------- | ------------------: |
| Final placement        |           **538th** |
| Total teams            |           **7,142** |
| Approximate percentile |        **Top 7.5%** |
| Award                  | **🥉 Bronze Medal** |

## 🙏 Acknowledgements

Thanks to Kaggle and Google for organizing the competition and providing the Gemma 4 model and starter resources.

---

\<p align="center">
&#x20; \<strong>Built with Gemma 4 · Submitted to Kaggle\</strong>\<br/>
&#x20; 🥉 Bronze Medal — Top 7.5%
\</p>
