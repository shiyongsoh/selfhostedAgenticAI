This is developed on weak hardware, as an experiment to turn ollama agentic. As I want a click and run solution, hence this is created.

Please use at your own risk, exercise critical thinking and do not blindly accept AI outputs as the only source of truth. (Ironic for a vibe coded project base). Note the computer behaviour at all times when running such agents as current security measures and cybersecurity measures are insufficient. Use it for purposes that benefit others whenever possible.



# Agent portal

Chat with AI agents that write and run their own code in an isolated sandbox. Each agent can use a different model, and a lead agent can hand work to the others. Everything is managed from one web page: **http://localhost:8080**.

```
 browser / other app ──▶ portal :8080 ─────────▶ Ollama (local, GPU/CPU)          ← default
                         chat UI + API          Hugging Face (Inference Providers) ← default
                         agent engine     ────▶ any endpoint you add: vLLM, llama.cpp, LM Studio,
                              │                 TGI, OpenAI-compatible APIs, Anthropic, other Ollama
                              ▼
                         sandbox  ← the only place agent code runs; sees only ./workspace
```

**One file.** `docker-compose.yml` contains everything: the portal's code, the sandbox's code, how to build both, and all settings. Nothing else is needed to run it.

## Requirements
- Docker with Compose v2.30 or newer (Docker Desktop on Windows and Mac, or Docker Engine on Linux). Check with `docker compose version`.
- Internet access for the first build. It downloads Python, Node, the Python packages and Ollama.
- Optional: an NVIDIA GPU with the NVIDIA container toolkit. Docker Desktop on Windows includes it.

## Start

Put `docker-compose.yml` in a folder and run this in that folder:

```powershell
docker compose up -d
```

On a machine **without an NVIDIA GPU**, use this instead:

```powershell
docker compose --profile cpu up -d --scale ollama=0
```

The first build takes a few minutes; later starts take seconds. A short `setup` step runs first. It creates `workspace`, `data` and `models` next to the file, each with a readme, and never overwrites files that already exist.

Then open http://localhost:8080 and:
1. **Models** page: download a model into Ollama (e.g. `qwen3:4b`, `gemma4:12b`, or a Hugging Face GGUF), or add a connection to another endpoint.
2. **Agents** page: pick each agent's model, instructions, tools and which agents it may delegate to. The default agents are `lead` (can delegate), `coder` and `vision`, all set to `qwen3:4b` until you change them.
3. Start a chat with the agent you want, usually `lead`.

## Commands
Run them in the folder with `docker-compose.yml`.

| Command | What it does |
|---|---|
| `docker compose up -d` | Start everything. Also rebuilds the images if you changed the code in the file. |
| `docker compose down` | Stop everything. Chats, agents, downloaded models and the workspace are kept. |
| `docker compose ps -a` | Show the services and their state (`setup` shows as exited; that's normal). |
| `docker compose logs -f portal` | Follow a service's logs (`portal`, `sandbox`, `ollama`, `setup`). |
| `docker compose exec sandbox bash` | Open a shell inside the sandbox, as the agents see it. |
| `docker compose build --no-cache` | Rebuild the images from scratch (e.g. to get newer packages), then run `docker compose up -d`. |
| `docker compose down -v` | Stop everything **and delete** downloaded models, saved API keys and the sandbox's pip installs. The folders are kept. |

## Folders

| Folder | What |
|---|---|
| `workspace/` | Files the agents read, write and run. Agents see it as `/workspace`. Put inputs in `inputs/`; agents are told to save results in `outputs/` and reusable code in `scripts/`. Chat attachments are saved to `inputs/`. |
| `data/` | Agents (`agents.json`), connections (`connections.json`) and chat history (`chats/`). Back it up to keep your setup. |
| `models/` | Drop `.gguf` files here, then click **Import** on the Models page. The portal only reads this folder. |

Some things are kept in Docker volumes rather than folders:
- API keys you enter in the portal are in `portal-secrets`.
- Downloaded models are in `ollama-models`.
- Packages agents install with `pip install --user` are in `agent-home`.

## Settings
All settings are optional. To change one, create a `.env` file next to `docker-compose.yml` with lines like `BIND_ADDR=0.0.0.0`, then run `docker compose up -d`. The list is also at the top of `docker-compose.yml`.

| Setting | Default | What it does |
|---|---|---|
| `PORTAL_API_KEY` | empty | Login key for the portal and its API. Empty means no login. |
| `BIND_ADDR` | `127.0.0.1` | `127.0.0.1` = this PC only. `0.0.0.0` = reachable from other machines; **set `PORTAL_API_KEY` first**. |
| `HF_TOKEN`, `ANTHROPIC_API_KEY`, `OPENAI_API_KEY` | empty | Pre-fill keys on first start. You can also enter keys on the Models page. |
| `OLLAMA_CONTEXT_LENGTH` | `8192` | Ollama's default context size. Lower it on small GPUs so models fit; raise it on big ones. |
| `OLLAMA_NUM_PARALLEL` | `1` | Requests Ollama handles at once. Raise it on big GPUs. |
| `SANDBOX_CPUS`, `SANDBOX_MEMORY` | `4`, `8g` | CPU and memory limits for agent code. |

## Models
Everything is done on the **Models** page.

- **Ollama (built in, runs on your machine).** Type a name and press **Download**:
  - From the Ollama library: `qwen3:4b`, `gemma4:12b`, … (browse https://ollama.com/library).
  - From Hugging Face: `hf.co/<user>/<repo>:<quant>`, e.g. `hf.co/bartowski/Llama-3.2-3B-Instruct-GGUF:Q4_K_M`. The repo must be **public and contain `.gguf` files** (usually named `…-GGUF`). Pick the quantization from the repo's Files tab; `Q4_K_M` is a good default.
  - Gated or private repos (e.g. `google/…`, `meta-llama/…`) can't be downloaded this way. Download the `.gguf` in your browser while signed in, put it in `models/`, then click **Import**.
- **Badges** show whether a model supports **tools** (needed to run commands and files), **vision** (needed to look at images) and **thinking**. A model without tools can only chat.
- **Hugging Face (built in, runs on Hugging Face's servers).** Click *Edit* on the Hugging Face card and add a token from https://huggingface.co/settings/tokens with the "Make calls to Inference Providers" permission. Then add repo IDs such as `Qwen/Qwen3-Coder-30B-A3B-Instruct` under *Add a model by ID*. Usage beyond the free monthly credit is billed to your Hugging Face account.
- **Anything else.** Use *Add connection* and enter the endpoint's URL and key. There are presets for vLLM, llama.cpp, LM Studio, TGI, OpenAI, OpenRouter, Anthropic and other Ollama servers. For a server on this PC outside Docker, use `host.docker.internal` instead of `localhost`.
- **Model size and hardware.** A model runs fast only if it fits in GPU memory. On a 4 GB GPU, 3–4B models at `Q4` are the practical limit; bigger ones run mostly on the CPU and are slow. On bigger GPUs, raise each agent's context length and `OLLAMA_NUM_PARALLEL`.

## Agents
Each agent has:
- a model;
- instructions;
- thinking, temperature, context length, maximum reply length and maximum step settings;
- tools: run commands, read and write files, view images and delegate;
- a list of agents it can delegate to.

Give `lead` a strong model and the workers cheaper or local ones. Delegated work appears inside the chat as a nested conversation, up to 4 levels deep.

In the chat you see the agent's thinking, its replies, every command with its live output, exit code and run time, and any errors. Failed commands are shown in red. **Stop** ends the run and kills running commands. Small models sometimes claim results they didn't get, so check the command cards.

## Changing the code
The code is inside `docker-compose.yml`. Each file starts with a line like `COPY <<'__MAIN_PY__' /app/main.py` and ends with the matching `__MAIN_PY__`.

| Code | Language | Where it runs |
|---|---|---|
| `main.py` | Python | Portal: API and web server |
| `engine.py` | Python | Portal: agent loop and tools |
| `providers.py` | Python | Portal: Ollama, OpenAI-compatible and Anthropic clients |
| `store.py` | Python | Portal: saving agents, connections and chats |
| `index.html`, `app.css`, `app.js` | HTML, CSS, JavaScript | Portal: the web page |
| `server.py` | Python | Sandbox: runs commands and handles files |

- **Small changes:** edit them in the file and run `docker compose up -d`; it rebuilds automatically. Every `$` in the code is written as `$$` in this file (Compose would otherwise treat it as a variable), so type `$$` when you add one.
- **Bigger changes:** copy the code out of the running containers and work on normal files:
  ```powershell
  docker compose cp portal:/app ./portal-code
  docker compose cp sandbox:/opt/sandbox/server.py ./server.py
  ```
  When you're done, paste the changed files back into their sections, doubling every `$`.

## API (for other projects)
No key is needed while `PORTAL_API_KEY` is empty. If you set one, send `Authorization: Bearer <key>`. Interactive docs: http://localhost:8080/docs

PowerShell:
```powershell
Invoke-RestMethod -Method Post http://localhost:8080/api/run -ContentType 'application/json' `
  -Body '{"agent":"lead","task":"Resize all images in inputs/ to 1024px wide into outputs/"}'
```

curl (Linux, Mac or Git Bash):
```bash
curl -X POST http://localhost:8080/api/run -H 'Content-Type: application/json' \
  -d '{"agent":"lead","task":"Resize all images in inputs/ to 1024px wide into outputs/"}'
```

It waits for the task to finish and returns `{ chat_id, status, answer, errors, usage }`. Add `"chat_id"` to continue the same chat, or `"wait": false` to return immediately.

| Endpoint | What it does |
|---|---|
| `/api/chats` | Create and list chats. Per chat: `POST /api/chats/{id}/messages`, `POST /api/chats/{id}/stop`, live `GET /api/chats/{id}/events` stream. |
| `/api/agents` | List, create, edit and delete agents. |
| `/api/connections` | Model connections and their models (`/models`, `/pull` to download, `/import` from the models folder). |
| `/api/files` | List, download (`/raw`) and upload (`/upload`) workspace files. |

## Isolation
- **Where agent code runs:** only in `sandbox`. It sees `workspace/` and nothing else from the host.
- **Restrictions:** it runs as a non-root user with all capabilities dropped and a read-only image, and has CPU, memory and process limits.
- **Network:** the sandbox is on its own network. It has internet access (for `pip install` and downloads) but can't reach Ollama, the portal's API keys or the Docker socket.
- **What this doesn't protect:** agents can still delete or change anything in `workspace/` and send data from it to the internet. Don't put files there that you can't lose or wouldn't share.

## Troubleshooting
- **The page is blank after an update.** Press Ctrl+F5 once to drop the browser's cached copy.
- **Replies are very slow.** The model doesn't fit in GPU memory. Use a smaller model or lower the agent's context length.
- **The agent says it ran something but there's no command card.** The model can't use tools (check its badges on the Models page), or it made the result up.
- **A download fails.** Read the message under the box. Hugging Face names must be `hf.co/<user>/<repo>:<quant>` for a public GGUF repo.
- **Port 8080 is already in use.** Change `"${BIND_ADDR:-127.0.0.1}:8080:8080"` in `docker-compose.yml` to another port on the left, e.g. `:8090:8080`.
- **Ollama doesn't start (no NVIDIA GPU).** Use the CPU command under [Start](#start).
