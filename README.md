# Ollama Study Agent

A small AI workflow demo by **Bharath Tadaka** (2nd-year BTech CSE, Sreyas Institute of Engineering and Technology).

Give it a topic. It runs a 4-step agent workflow using a **local LLM (Ollama + Qwen3)** and saves study notes as a markdown file. No cloud API key needed — the model runs on your own laptop.

## Workflow

```
topic
  |
  v
1. Study Plan  ->  2. Simple Explanation  ->  3. Practice MCQs (5)  ->  4. Revision Notes
  |
  v
study-notes-<topic>.md
```

Each step is a separate prompt sent to the local Ollama API (`http://localhost:11434/api/generate`). The outputs are combined into one markdown file.

## Tech

- Python 3 (standard library only — no pip packages)
- Ollama local LLM API (default model: `qwen3:8b`)
- argparse CLI, markdown output

## Setup

1. Install Python 3.
2. Install Ollama from https://ollama.com
3. Download the model:

```bash
ollama pull qwen3:8b
```

## Run

Test without Ollama (sample output, clearly labelled as demo):

```bash
python study_agent.py "Binary Search" --demo
```

Real mode (uses your local Ollama model):

```bash
python study_agent.py "Binary Search"
python study_agent.py "Operating System Scheduling"
```

Use a different model:

```bash
OLLAMA_MODEL=qwen3:8b python study_agent.py "DBMS Normalization"
# or
python study_agent.py "DBMS Normalization" --model qwen3:8b
```

Output is saved to `study-notes-<topic>.md` (change with `--output file.md`).

## Example output

See [`examples/binary-search-demo-output.md`](examples/binary-search-demo-output.md) — real output of the `--demo` command above. Demo mode uses sample text so anyone can test the workflow; real mode generates fresh content with the local model.

If Ollama is not running, the program stops with a clear fix message instead of crashing:

```
Error: could not connect to Ollama.
Fix:
  1. Install Ollama from https://ollama.com
  2. Run:  ollama pull qwen3:8b
  3. Make sure Ollama is running, then try again.
```

## What I learned

- How to call a local LLM through an HTTP API from Python (stdlib `urllib`, JSON payloads)
- Designing a multi-step agent workflow: one big task split into small prompts (plan → explain → quiz → revise)
- Writing prompts that give exam-friendly output (simple English, answer below each MCQ)
- Error handling so the tool fails with instructions, not a traceback
- A `--demo` mode so others can test the project without a GPU/model download

## Future work

- Feed the output of one step into the next step (true agent chaining)
- Add a simple web UI
- Save notes per subject and track revision dates
- Try tool-calling / MCP-style tools with the local model

## Honest note

This is a learning project by a fresher student. Demo mode output is sample text written by me; real mode output comes from the local Qwen3 model and should be checked before exam use.
