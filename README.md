# VEXinWorks Local AI Agent

Self-extending AI agent that runs entirely on João's Ubuntu workstation.
Uses Ollama (local LLM) + Odysseus (skills/memory/RAG) to assist with the VEXinWorks
3D printing business.

## Install
```bash
# Already on PATH; otherwise:
chmod +x vexin_agent.py
# Edit ODY_ENDPOINT_ID if your local Ollama endpoint ID differs
```

## Usage
```bash
./vexin_agent.py self-test              # verify everything works
./vexin_agent.py chat "your question"   # single-shot Q&A
./vexin_agent.py remember -t "fact"     # store a memory
./vexin_agent.py recall -q "query"      # search memories
./vexin_agent.py add-skill --name=X ... # teach Odysseus a new skill
./vexin_agent.py serve                  # run as queue listener
```

## Architecture
```
+--------------------+        +---------------+
| Hermes (me)        |        | Other tools   |
+--------+-----------+        +-------+-------+
         |                            |
         | delegate_task              | invoke
         v                            v
+----------------------------------------+
| vexin_agent.py (this)                  |
+--+---------------+---------------+------+
   |               |               |
   v               v               v
Ollama         Odysseus         Local FS
:11434         :7000            ~/projects
```

## Auto-extension
The agent can teach itself: any skill you add via `add-skill` becomes available to
Odysseus (which the agent queries), creating a self-reinforcing knowledge loop.
