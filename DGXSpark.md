# NVIDIA DGX Spark: Open WebUI + Ollama Setup Guide 

This guide covers launching the bundled **Open WebUI + Ollama** Docker container on NVIDIA DGX Spark with both the web UI (`8080`) and Ollama API (`11434`) bound to loopback, running **Qwen 4** or **Meta Muse Glimmer 1.5**, connecting **Claude Code** and **OpenCode**, and managing persistent sessions.

---

## 1. Prerequisites & First-Time Setup

Ensure your user can run Docker commands without `sudo` (only required once):

```bash
sudo usermod -aG docker $USER
newgrp docker
```

---

## 2. Build the image with Ollama 0.40.26

Save this as `Dockerfile`:

```dockerfile
FROM ghcr.io/open-webui/open-webui:ollama
RUN curl -fsSLo /tmp/ollama-install.sh https://ollama.com/install.sh \
    && OLLAMA_VERSION=0.40.26 sh /tmp/ollama-install.sh \
    && rm /tmp/ollama-install.sh
```

From the directory containing the Dockerfile:

```bash
docker build -t open-webui-local:ollama-0.40.26 .
```

This installs a prebuilt Ollama release inside the bundled image. The Ollama version is pinned; the base image and installer script are not. For a future update, replace `0.40.26` with the release you want and build under a new tag. To request the installer’s unpinned default instead, remove `OLLAMA_VERSION=0.40.26` and build with `--no-cache` under a separate tag. Neither build replaces an existing container. No update is needed for the Qwen setup documented here.

---

## 3. Initial Launch (Persistent Volumes, API Port & 64K Context)

For a fresh setup, run this once after building the image. If `open-webui` already exists, use the session commands below instead.

```bash
docker run -d \
  -p 127.0.0.1:8080:8080 \
  -p 127.0.0.1:11434:11434 \
  -e OLLAMA_HOST=0.0.0.0:11434 \
  -e OLLAMA_CONTEXT_LENGTH=65536 \
  --gpus=all \
  -v open-webui:/app/backend/data \
  -v open-webui-ollama:/root/.ollama \
  --name open-webui \
  open-webui-local:ollama-0.40.26
```

### Configuration Notes
* **Localhost Binding (`127.0.0.1:...`):** Keeps both Open WebUI (`8080`) and Ollama's API (`11434`) bound to localhost rather than exposed to your broader network. `OLLAMA_HOST` lets Ollama listen on the container’s interfaces; Docker still publishes the API only on the Spark’s loopback interface.
* **64K Context (`OLLAMA_CONTEXT_LENGTH=65536`):** Coding agents send large system prompts and tool schemas; raising Ollama's default context length helps avoid premature truncation.
* **Manual Session Control:** `--restart always` is omitted so you can cleanly stop and start sessions on demand.
* **Persistent Storage:** All chats, accounts, and model weights live in named Docker volumes (`open-webui` and `open-webui-ollama`) respectively for WebUI data and Ollama data.

---

## 4. Pull a model and verify GPU placement

Open `http://localhost:8080` from the machine running the container and create the initial administrator account if needed. Pull Qwen if it is not already installed:

```bash
docker exec open-webui ollama pull qwen4:35b-a3b
```

Select `qwen4:35b-a3b` in Open WebUI and send a message. While the model is still loaded, check:

```bash
docker exec open-webui ollama ps
```

On the tested setup, Qwen reported `100% GPU`, context `65536`, and runner `llamacpp`. It felt snappier than Muse in interactive use; no controlled quality comparison was performed.

Muse remains an option. To install it if needed:

```bash
docker exec open-webui ollama pull muse-glimmer-1.5:latest
```

---

## 5. Connect Coding Agents (Claude Code & OpenCode)

These examples point coding agents running on the same machine to the loopback Ollama API. The Qwen GPU check above was in Open WebUI, not a coding-agent compatibility test.

### Claude Code
Ollama natively speaks Anthropic's Messages API. Set these environment variables before launching `claude`:

```bash
export ANTHROPIC_BASE_URL="http://localhost:11434"
export ANTHROPIC_AUTH_TOKEN="ollama"
export ANTHROPIC_API_KEY=""
claude --model qwen4:35b-a3b
```

### OpenCode
Add Ollama as a provider in `~/.config/opencode/opencode.json`:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "provider": {
    "ollama": {
      "npm": "@ai-sdk/openai-compatible",
      "name": "Ollama",
      "options": {
        "baseURL": "http://localhost:11434/v1"
      },
      "models": {
        "qwen4:35b-a3b": { "name": "Qwen 4 35B-A3B" }
      }
    }
  }
}
```

Then run OpenCode and select `qwen4:35b-a3b` under the `ollama` provider.

### Verify the context length

After sending a prompt from the coding agent, run `docker exec open-webui ollama ps` on the Spark while the model is loaded. Find the model’s row and check the `CONTEXT` column for `65536`. If it differs, record what you see—the server default alone doesn’t confirm what the loaded model is using.

---

## 6. Day-to-Day Session Management (Preserving History)

Stopping and starting the container preserves your chat history, user accounts, and downloaded model weights because they reside in Docker volumes.

### Stop Open WebUI and Ollama
Frees GPU and unified memory while keeping all data intact:

```bash
docker stop open-webui
```

### Resume / Start a Session Later
Starts the existing container with your previous chats, models, port mappings, and `OLLAMA_CONTEXT_LENGTH=65536` intact:

```bash
docker start open-webui
```

`docker start` resumes the existing container; it does not update the image.

### Check Status & Logs
```bash
docker ps -a --filter "name=open-webui"
docker logs -f open-webui
```

---

## 7. Storage Inspection & Cleanup

### Check Volume Disk Usage
```bash
docker system df -v
```

### Remove a Specific Model
```bash
docker exec -it open-webui ollama rm muse-glimmer-1.5
```

### Check before removing Docker images

```bash
docker ps -a --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}'
docker image ls
```

Keep the image used by `open-webui` and any stopped container you want for rollback. Docker images and Ollama model downloads are separate; use `docker exec open-webui ollama list` to see the installed models.
