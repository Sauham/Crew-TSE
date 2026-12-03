# CrewAI Support Engineer take-home

What's in here:

| Path | What it is |
|---|---|
| `market_brief/` | Part 1. A crew made with `crewai create crew`, running on Gemini |
| `README.md` | This file. Setup steps, versions, the error I hit |
| `TICKETS.md` | Part 2. Tickets A and B |
| `AI_USAGE.md` | Which AI tools I used and how |

All times are UTC.

---

## Part 1: from a clean copy to a successful run

Tested on Windows 11 with PowerShell. The macOS/Linux commands are the same except where noted.

### 1. Install uv

CrewAI uses `uv` for environments and installs. Use the official installer, which puts `uv` on your PATH:

```powershell
# Windows (PowerShell)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

```bash
# macOS / Linux
curl -LsSf https://astral.sh/uv/install.sh | sh
```

Open a new terminal, then check: `uv --version`.

Note: I first installed uv with `pip install --user uv`. That put `uv.exe` in a folder that isn't on PATH, and it caused the error described below. Use the installer above.

### 2. Install the CrewAI CLI on a supported Python

CrewAI supports Python 3.10 to 3.13. Pin the version, because your machine's default Python might be newer (mine is 3.14):

```powershell
uv tool install crewai --python 3.13
crewai version
```

If uv says it can't find Python 3.13, run `uv python install 3.13` first.

### 3. Get the project

Unzip the submission (or clone the repo), then:

```powershell
cd market_brief
```

To build it from scratch instead, here is how I created it:

```powershell
crewai create crew market_brief --classic
# provider: 3 (gemini), model: 1 (gemini/gemini-3.8-flash), API key: press Enter to skip
```

`--classic` gives the YAML template (`agents.yaml`, `tasks.yaml`). Without it, CLI 1.15.47 starts an interactive agent builder.

### 4. Add your API key

```powershell
copy .env.example .env      # macOS/Linux: cp .env.example .env
```

Open `.env` and set `GEMINI_API_KEY`. Get a key at https://ai.dev/apikey. The free tier is enough.

Keys needed to run:

| Variable | Required | Notes |
|---|---|---|
| `GEMINI_API_KEY` | yes | Google AI Studio key |
| `MODEL` | yes | Already set in `.env.example` to `gemini/gemini-3.5-flash-lite` (see "Things I also saw" for why not the default `gemini-3.8-flash`) |

`.env` is in `.gitignore`. No key is committed anywhere in this repo.

### 5. Install dependencies and run

```powershell
crewai install
crewai run
```

`crewai install` creates `.venv` from `uv.lock`, so you get the same package versions I had. It picks Python 3.13 by itself, because `pyproject.toml` says `requires-python = ">=3.10,<3.14"`.

A successful run looks like this:
- The researcher agent and then the reporting analyst agent print their steps.
- At the end CrewAI asks `View trace? [y/N] (20s timeout)`. Press Enter, or wait 20 seconds.
- The process exits with no traceback.
- A new `report.md` appears in `market_brief/`, with a report on "AI agents in customer support".

My successful run is included as [`market_brief/report.md`](market_brief/report.md).

### What I changed from the template

- Topic in `src/market_brief/main.py`: `AI LLMs` → `AI agents in customer support`.
- Added `.env.example`, extended `.gitignore`, and replaced the template README with a pointer to this one.
- Removed the AI coding-assistant instruction files the 1.15.47 template creates (`AGENTS.md`, `CLAUDE.md`, `CURSOR.md`, `GEMINI.md`) and the empty `.git` folder it starts. The crew doesn't need them to run.

---

## Versions

| What | Version | How I checked |
|---|---|---|
| CrewAI CLI (global, `uv tool`) | 1.15.47 | `crewai version` |
| CrewAI in the project venv | 1.15.47 | `uv run python -c "import crewai; print(crewai.__version__)"` |
| Python, CLI tool environment | 3.13.14 | `pyvenv.cfg` in the uv tool folder |
| Python, project venv | 3.13.14 | `uv run python --version` |
| Python, system default | 3.14.6 | `python --version` |
| uv | 0.13.10 | `uv --version` |

**Do they differ?** Not right now: both are 1.15.47. That's only because I installed the CLI and created the project on the same day. They are two separate installs:

- The CLI lives in its own uv tool environment. It changes only when you run `uv tool upgrade crewai`.
- The project uses whatever `uv.lock` pins. `pyproject.toml` allows anything from `>=1.15.47` up to `<2.0.0`, so a later `uv lock --upgrade` can move the project ahead of the CLI, and an old project can sit behind a new CLI.

**Why it matters when helping a customer:**

- `crewai version` tells you what the CLI is. It does not tell you what their crew actually runs on. For a bug report, the number that counts is the one inside the project venv (or in `uv.lock`, or on the AMP build log).
- The CLI writes the template. A new CLI can scaffold files or flags that an older library in the project doesn't understand, and the reverse.
- The CLI can sit on a different Python from the project. On this machine my first CLI install landed on Python 3.14, even though `crewai` 1.15.47 declares `Requires-Python: <3.14,>=3.10`. The project venv still got 3.13. A customer could hit a 3.14-only problem in the CLI while their crew is fine, or the other way round.

So the first thing I ask on a ticket is: the output of `crewai version`, `uv run python -c "import crewai; print(crewai.__version__)"`, and `uv run python --version`, all run from inside the project folder.

---

## The error I hit

### What happened

The first time I ran `crewai install`, I got this and nothing else:

```
An unexpected error occurred: [WinError 2] The system cannot find the file specified
```

The message doesn't say which file.

### How I found the cause

1. `WinError 2` is what Windows returns when a program tries to start an executable that doesn't exist. So my guess was that the CLI was shelling out to something missing, not that a project file was gone.
2. `crewai install` is a wrapper around `uv`. The traceback from a later `crewai run` confirms the CLI calls uv as a separate process: `Command '['uv', 'run', 'run_crew']' returned non-zero exit status 1`.
3. `which uv` (`where uv` in cmd) found nothing.
4. I had installed uv with `pip install --user uv`. That puts `uv.exe` in `%APPDATA%\Python\Python314\Scripts`, and that folder wasn't on my PATH. `python -m uv` worked, but a bare `uv` didn't. The CLI needs the bare `uv`.

### Fix

I added that Scripts folder to PATH, and `crewai install` worked straight away. The cleaner fix, and the one the README uses, is to install uv with the official installer, which adds it to PATH.

Support takeaway: `[WinError 2]` from any `crewai` command on Windows usually means `uv` isn't on PATH. Ask for the output of `where uv`.

### Things I also saw

- **Gemini 503 on the default model.** With my key in place, `gemini-3.8-flash` failed twice in a row:
  `google.genai.errors.ServerError: 503 UNAVAILABLE. {'error': {'code': 503, 'message': 'This model is currently experiencing high demand. Spikes in demand are usually temporary. Please try again later.', 'status': 'UNAVAILABLE'}}`
  The request got through authentication, so the key was fine. The 503 came from Google, not from CrewAI or my code. I switched `MODEL` to `gemini/gemini-3.5-flash-lite`, the other option the CLI listed, and the run finished on the first try. On a ticket, this is the line that separates "provider is overloaded" from "your setup is broken".
- **`'charmap' codec can't encode character` on Windows.** When I sent the output to a log file, CrewAI's event handlers printed lines like `Sync handler error in on_task_completed: 'charmap' codec can't encode character '✅'`. That's CrewAI printing emoji to a non-UTF-8 Windows console. The run still finished and wrote `report.md`. Setting `$env:PYTHONUTF8 = "1"` before `crewai run` avoids it.

- **Missing key (caused on purpose).** I ran `crewai run` before adding a key. The message is clear and tells you what to do:
  ``crewai.llms.base_llm.MissingAPIKeyError: GEMINI_API_KEY is required for model 'gemini-3.8-flash' but is not set or is still the placeholder 'YOUR_API_KEY'. Add GEMINI_API_KEY=<your-api-key> to the .env file in your project root, then run `crewai run` again.``
  It only fails at the first LLM call, after the crew has started, not when the crew starts up. The template's `main.py` also wraps it in a generic `Exception("An error occurred while running the crew: ...")`, so a customer pasting only the last line still shows us the real cause, but not the stack.
- **CLI on Python 3.14.** `uv tool install crewai` with no `--python` used my system Python 3.14.6 and installed without any warning, even though CrewAI says it needs <3.14. `crewai version` still worked, but it's an unsupported setup. That's why step 2 pins `--python 3.13`.
