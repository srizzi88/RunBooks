# NVIDIA DGX Spark: Open WebUI + Ollama Setup Guide 

This guide covers launching the bundled **Open WebUI + Ollama** Docker container on NVIDIA DGX Spark with both the web UI (`8080`) and Ollama API (`11434`) exposed, running **Meta Muse Glimmer 1.5** (`muse-glimmer-1.5`), connecting **Claude Code** and **OpenCode**, and managing persistent sessions.

---

## 1. Prerequisites & First-Time Setup

Ensure your user can run Docker commands without `sudo` (only required once):

```bash
sudo usermod -aG docker $USER
newgrp docker
```

---

## 2. Initial Launch (Persistent Volumes, API Port & 64K Context)

Run this command once to pull the container image, create persistent Docker volumes, expose both Open WebUI and Ollama locally, and set a 64K default context window for coding agents:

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
  ghcr.io/open-webui/open-webui:ollama
```

### Configuration Notes
* **Localhost Binding (`127.0.0.1:...`):** Keeps both Open WebUI (`8080`) and Ollama's API (`11434`) bound to localhost rather than exposed to your broader network. `OLLAMA_HOST` lets Ollama listen on the container’s interfaces; Docker still publishes the API only on the Spark’s loopback interface.
* **64K Context (`OLLAMA_CONTEXT_LENGTH=65536`):** Coding agents send large system prompts and tool schemas; raising Ollama's default context length helps avoid premature truncation.
* **Manual Session Control:** `--restart always` is omitted so you can cleanly stop and start sessions on demand.
* **Persistent Storage:** All chats, accounts, and model weights live in named Docker volumes (`open-webui` and `open-webui-ollama`) respectively for WebUI data and Ollama data. With Docker’s default data directory, look for large Ollama model files in `/var/lib/docker/volumes/open-webui-ollama/_data/models/blobs/`.

---

## 3. Pull & Run `muse-glimmer-1.5`

1. Open `http://localhost:8080` in your browser and create your initial local administrator account.
2. Click the **Select a model** dropdown at the top left, type `muse-glimmer-1.5`, and click **Pull "muse-glimmer-1.5" from Ollama.com**.
3. Once the ~19 GB download finishes, select `muse-glimmer-1.5` from the dropdown to start chatting in the browser.

Optional CLI pull inside the running container:

```bash
docker exec -it open-webui ollama pull muse-glimmer-1.5
```

---

## 4. Connect Coding Agents (Claude Code & OpenCode)

With the container running and port `11434` exposed, you can point local coding agents on your DGX Spark directly to Ollama:

### Claude Code
Ollama natively speaks Anthropic's Messages API. Set these environment variables before launching `claude`:

```bash
export ANTHROPIC_BASE_URL="http://localhost:11434"
export ANTHROPIC_AUTH_TOKEN="ollama"
export ANTHROPIC_API_KEY=""
claude --model muse-glimmer-1.5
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
        "muse-glimmer-1.5": { "name": "muse-glimmer-1.5" }
      }
    }
  }
}
```

Then run OpenCode and select `muse-glimmer-1.5` under the `ollama` provider.

### Verify the context length

After sending a prompt from the coding agent, run `docker exec open-webui ollama ps` on the Spark while the model is loaded. Find the model’s row and check the `CONTEXT` column for `65536`. If it differs, record what you see—the server default alone doesn’t confirm what the loaded model is using.

---

## 5. Day-to-Day Session Management (Preserving History)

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

## 6. Storage Inspection & Cleanup

### Check Volume Disk Usage
```bash
docker system df -v
```

### Remove a Specific Model
```bash
docker exec -it open-webui ollama rm muse-glimmer-1.5
```

### Complete Removal (Wipes Container, Models, and Chat History)
Only run these commands if you want to permanently delete everything. Back up anything you want to keep before deleting the volumes. Removing `open-webui` deletes stored chats and accounts; removing `open-webui-ollama` deletes downloaded models:

```bash
docker stop open-webui
docker rm open-webui
docker volume rm open-webui-ollama open-webui
```

