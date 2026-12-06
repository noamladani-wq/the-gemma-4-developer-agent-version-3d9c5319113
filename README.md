# the-gemma-4-developer-agent-version-3d9c5319113


Model

The submission uses the competition-provided model:

Model: gemma-4-31b-it-qat-w4a16-ct

Adapter: main_lora

The model configuration includes:

Temperature: 0.2

Top-p: 0.95

Thinking budget: 4,096 tokens

Maximum output tokens: 8,192

Agent Architecture

The submission follows the competition's declarative agent configuration.

The root agent is defined in agent.yaml and uses the following tools:

run_command — execute commands in the repository environment.

read_file — inspect repository files.

edit_file — modify existing files.

write_file — create or overwrite files.

get_status — inspect the current task and execution status.

submit_patch — submit the generated patch.

get_code_neighbors — explore relationships between code symbols.

search_similar_code — find related code through the repository's code intelligence graph.

get_code_subgraph — inspect relationships between selected code symbols.

Repository Structure

The submission is organized around the following files:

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

The submission retains the competition starter assets and adapters, with a customized root agent and model/evaluation configuration.

Evaluation Configuration

The submitted configuration uses:

Maximum tool calls: 28

Maximum execution time: 8 minutes per task

Maximum reasoning turns: 80

Command timeout: 240 seconds

The agent works inside the competition-provided sandbox and submits changes as patches. The evaluation harness subsequently verifies submitted patches against the relevant tests.

Development

The solution was developed using a Kaggle notebook.

The notebook was used to:

Inspect the competition-provided files and evaluation documentation.

Examine the starter submission and agent configuration.

Copy the starter submission into a working directory.

Customize the agent and sampling configurations.

Package the final submission as a ZIP archive.

Final Result --> 0.17 resolution rate

Achieving 538th place out of 7,142 teams and earning a Bronze Medal was a rewarding experience.

This project gave me practical experience with AI coding agents, repository-level software engineering, LLM-based code analysis, agent tool use, and benchmark evaluation.

