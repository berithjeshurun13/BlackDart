# BlackDart

Local desktop runtime that combines:

- **[PyHive](https://github.com/berithjeshurun13/pyhive)** — agentic AI orchestration (agents, tools, workflows; async + sync)
- **[pyseed_dtypes](https://github.com/berithjeshurun13/pyseed_dtypes)** — strict semantic types (tensors, NLPU, imaging, geometry, audio)
- **Tauri + Rust** — native desktop shell (replaces pywebview)
- **FastAPI** — worker HTTP layer (replaces Flask)

BlackDart is the modular UI + worker surface for PyHive pipelines: a Tauri/Rust host, FastAPI microservices, and pyseed_dtypes-backed data semantics.

## Stack

| Layer | Technology | Role |
|-------|------------|------|
| Desktop shell | **Tauri + Rust** | Native window, system bridge, secure IPC |
| Frontend | Web UI (`slyph.ui/`) | Dashboard, docks, terminal, monitors, settings |
| Workers | **FastAPI** | Local HTTP APIs for assets, emb, AI, speech, logging |
| Agents / workflows | **[PyHive](https://github.com/berithjeshurun13/pyhive)** | LLM agents, tools, orchestration |
| Data types | **[pyseed_dtypes](https://github.com/berithjeshurun13/pyseed_dtypes)** | Immutable semantic tensors, NLPU, imaging, signal types |

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│  Tauri + Rust shell  →  web UI (dashboard)               │
│  IPC: CPU/GPU/mem, network, modules, jobs                │
└────────────┬─────────────────────────────────────────────┘
             │ localhost HTTP
┌────────────▼─────────────────────────────────────────────┐
│  FastAPI workers                                         │
│  serve · emb · ai · logger · vce · nlpu · htdoc · doctor │
└────────────┬─────────────────────────────────────────────┘
             │
     ┌───────┴────────┐
     ▼                ▼
  PyHive          pyseed_dtypes
  (agents)        (semantic types)
```

| Path | Role |
|------|------|
| `bin/slyph/` | Desktop host entry (migrating to Tauri + Rust) |
| `slyph.ui/` | Dashboard UI (docks, terminal, system monitor, settings) |
| `slyph.workers/` | FastAPI microservices |
| `slyph.memory/` | Hierarchical knowledge graph (`Net → Node → Tree → Branch → Leaf`) |
| `shared/` | Shared modules, libs, binaries |
| `runtime/` | Bundled runtimes (Python, C/MinGW, Java) |
| `logs/` | Daily log files (written by `sl.worker.logger`) |
| `disks/` | Local disk / volume storage |

## Ecosystem

| Project | Role |
|---------|------|
| [PyHive](https://github.com/berithjeshurun13/pyhive) | Core agent framework — composable LLM agents, tools, workflows |
| [pyseed_dtypes](https://github.com/berithjeshurun13/pyseed_dtypes) | Semantic type system — tensors, biblical/NLPU structures, imaging, audio, geometry |
| **BlackDart** (this repo) | Desktop shell + FastAPI workers that expose local services for PyHive |

Install PyHive and pyseed_dtypes in the same environment so imports resolve together with BlackDart workers.

## Environment

Set the project root before starting any worker or the desktop shell:

```powershell
$env:MY_SLYPH_AI = "H:\Slyph.ai"
```

Optional:

| Variable | Used by | Purpose |
|----------|---------|---------|
| `INSIGHT_DATA` | `sl.worker.nlpu` | Path containing `nltk_data/` |
| `SERVER_TOKEN` | private serve | Bearer token (auto-generated if unset) |
| `ENCRYPTION_PASSPHRASE` | private serve | AES-GCM passphrase (auto-generated if unset) |

## Workers

| Worker | Entry | Default port | Purpose |
|--------|-------|--------------|---------|
| **serve** (public) | `sl.worker.serve/slservepub.py` | `6016` | Static assets, project/music APIs, file watcher |
| **serve** (private) | `sl.worker.serve/slserverpriv.py` | `6018` | HTTPS static serve with Bearer auth + encryption at rest |
| **vce** | `sl.worker.vce/giga-speech/Server.py` | `6011` | Speech-to-text (Vosk + FFmpeg) |
| **logger** | `sl.worker.logger/sllogger.py` | `6023` | Central log sink (`/log/`, `/get`, `/ping`) |
| **ai** | `sl.worker.ai/slwkai.py` | `6027` | AI respond endpoint (Ollama / FastAPI) |
| **emb** | `sl.worker.emb/slminlm.py` | `6056` | Semantic embeddings & similarity (`all-MiniLM-L6-v2` + FAISS) |
| **nlpu** | `sl.worker.nlpu/nlpux.py` | — | Hybrid NLP chunking (rule / NER / combined); aligns with pyseed_dtypes NLPU |
| **htdoc** | `sl.worker.htdoc/slhtdoc.py` | — | HTML → PDF via wkhtmltopdf |
| **doctor** | `sl.worker.doctor/sldoc.py` | — | Runtime health checks |

Most workers accept `--port` (and emb also `--logger_port`).

### Embedding API (`6056`)

| Method | Path | Description |
|--------|------|-------------|
| `GET` | `/ping` | Health check |
| `POST` | `/embed` | Embed a list of texts |
| `POST` | `/analyze` | Rank dataset by similarity to a query |
| `POST` | `/batch` | Multiple queries against one dataset |
| `GET` | `/upload` | Index a text file into FAISS (`filename`, `ids`) |
| `GET` | `/up-fetch` | Query an indexed corpus (`ids`, `query`) |

### Public serve API (`6016`)

- Static files under `slyph.workers/sl.worker.serve/Public/static/`
- Projects: `/project/add|ren|remove|clone/...`, record add/remove
- Music playlists: `/music/create|add|rm|remove/...`
- Listing / upload: `/list/<folder>`, `/upload/<folder>`

## Quick start

```powershell
# 1. Point to the install root
$env:MY_SLYPH_AI = "H:\Slyph.ai"

# 2. Start core workers (separate terminals)
python slyph.workers\sl.worker.logger\sllogger.py
python slyph.workers\sl.worker.serve\slservepub.py
python slyph.workers\sl.worker.emb\slminlm.py

# 3. Optional workers
python slyph.workers\sl.worker.vce\giga-speech\Server.py
python slyph.workers\sl.worker.ai\slwkai.py

# 4. Launch the desktop UI (Tauri + Rust host)
#    cargo tauri dev
#    (legacy: python bin\slyph\binaries\Win\slwinrendef.py)
```

The UI loads `slyph.ui/dashboard.html` and pulls CSS/JS/audio from `http://127.0.0.1:6016/`. System stats and module commands go through the Tauri/Rust IPC bridge.

## Memory model

`slyph.memory/ds.py` defines a nested knowledge structure:

**Net → Node → Tree → Branch → Leaf**

Plus a footprint layer (`FootprintKnowledgeSystem`) for transverse links (`influences`, `depends_on`, `references`, `extends`, `contradicts`) with front/reverse/transverse traversal.

Typed payloads and domain structures lean on [pyseed_dtypes](https://github.com/berithjeshurun13/pyseed_dtypes) (tensors, NLPU trees, imaging, audio waveforms) when crossing the agent / worker boundary via PyHive.

## Dependencies (high level)

**Desktop**

- Tauri, Rust toolchain

**Workers / Python**

- FastAPI, uvicorn
- [PyHive](https://github.com/berithjeshurun13/pyhive), [pyseed_dtypes](https://github.com/berithjeshurun13/pyseed_dtypes)
- sentence-transformers, faiss, numpy, scikit-learn
- psutil, GPUtil
- nltk, vosk, pydub, soundfile
- cryptography, watchdog, httpx / requests, ollama

Speech conversion expects **FFmpeg** on `PATH`. HTML→PDF expects **wkhtmltopdf** under `sl.worker.htdoc/`.

## Notes

- Target platform: **Windows** (path conventions, bundled MinGW/runtime).
- `MY_SLYPH_AI` is required; workers exit if it is missing.
- Private serve stores generated credentials under `sl.worker.serve/instance_private/` when env vars are not set — treat that directory as secret.
- Shell migration: pywebview → **Tauri + Rust**; HTTP workers: Flask → **FastAPI**.
