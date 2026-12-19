# Contributing to Aios

Aios is an open-source orchestration layer for "digital coworkers": natural language in, an
execution plan out, the plan executed, and every result independently verified before it is
reported as done. Contributions are welcome!

## Project Structure

```
Aios/
├── app.py                      # Desktop entry point (Qt bubble + workspace UI)
├── settings.py                 # Settings panel (model catalog / install helpers)
├── src/
│   ├── shared/types.py         # Core data models (Intent, TaskStep, ActionResult, ...)
│   ├── orchestrator/
│   │   ├── intent_engine.py        # Natural language -> structured intent
│   │   ├── planning_engine.py      # Intent -> execution plan
│   │   └── verification_engine.py  # ActionResult -> verified or not (checks the real disk)
│   ├── execution/plan_executor.py  # Walks a plan's steps in dependency order
│   └── adapters/               # Runtime boundary: SCR Runtime over a Node bridge
├── examples/verified_delegation.py # Runnable demo: the agent claims "done", Aios checks
├── tests/                      # Core test suite (pure Python, no GUI, no Node)
└── requirements.txt            # Desktop app dependencies
```

## Key Design Decisions

- **Verification is independent** — a step is only "done" when a check ran against reality
  (the disk, the runtime's exit code), never because the agent said so. File checks fail closed
  when no path is given.
- **One execution boundary** — `RuntimeAdapter` is the only thing that talks to SCR Runtime;
  the orchestrator never executes anything itself.
- **Honest failures** — a plugin with no backend returns a real failure, never a fake success.
- **Non-blocking UI** — execution runs on a background thread with its own asyncio loop
  (`RuntimeController` in `app.py`).

## Setup

Core (no GUI, no Node, no model):

```bash
git clone https://github.com/harshitgavita-07/Aios.git
cd Aios
pip install pytest
python examples/verified_delegation.py
python -m pytest
```

Desktop app (additionally needs PySide6 and a sibling SCR checkout):

```bash
pip install -r requirements.txt
# requires a sibling checkout at ../SCR with `npm run build` already run there
npm install
python app.py
```

## PR Guidelines

- Keep changes focused and minimal
- Run `pytest` before submitting; add a test for any behaviour change
- Never make a check pass when it could not run — fail closed instead
- Update README if your change affects usage or adds features

## Ideas for Contribution

- 🔌 **Plugin backends** — wire more plugins through the SCR Runtime bridge (browser, git, filesystem)
- 🎤 **Voice I/O** — Add speech-to-text input and TTS output
- ⌨️ **Global hotkey** — Summon the assistant from anywhere on the desktop
- 💾 **Conversation memory** — Persist chat history across sessions
- 🎨 **UI themes** — Light mode, custom color schemes
- 📎 **File/image input** — Drag and drop files for context
