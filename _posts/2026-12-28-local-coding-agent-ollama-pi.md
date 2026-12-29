---
layout: post
title:  "A local coding agent on a 4 GB laptop GPU: Ollama, Qwen3-Coder and Pi"
date:   2026-12-28T12:00:00.000Z
categories: devops
---
I wanted a coding model running locally on my system (Linux Mint 22.3, an NVIDIA T1200 with 4 GB of VRAM, 62 GB of RAM, an i7-11800H), with read and write access limited to a project folder. In oder to make that happen I had some hurdles to get past first: a graphics mode that was quietly blocking the driver, a context window default that makes agents useless, and a sandbox that needed its networking thought through. Here's the whole path, dead ends and all.

The short version: a 30B model runs at 23 to 25 tokens/s on this machine, because most of it sits in system RAM and the 4 GB card only has to hold part of every layer, allowing for a more capable model with a more useful context window.

## Determining the system state

In order to determine what my system was capable of, I ran a series of diagnostic commands. The script here looks at the kernel version, secure boot state, DKMS status (looking for the NVIDIA module), and the current graphics mode.

```bash
for cmd in \
  "uname -r" \
  "mokutil --sb-state" \
  "dkms status" \
  "prime-select query"
do
  echo "===== $cmd ====="
  bash -c "$cmd" 2>&1
  echo "(exit code: $?)"
  echo
done
```

For my initial check I saw that things were not set up to use the NVIDIA GPU, which explained why `nvidia-smi` failed in the next step.

## Getting the NVIDIA driver to load

The starting point:

```
$ nvidia-smi
NVIDIA-SMI has failed because it couldn't communicate with the NVIDIA driver.
```

That message means the userspace tools are installed, but the kernel module isn't loaded. The usual suspects, and what ruled each one out:

| Suspect | Check | Result |
|---|---|---|
| Secure Boot blocking the module | `mokutil --sb-state` | Disabled |
| Module not built for this kernel | `dkms status` and `uname -r` | Built for the running kernel |
| `nouveau` grabbed the card | `lsmod` filtered for nvidia and nouveau | Neither loaded |

Nothing was loaded at all, and `lspci -nnk` showed the T1200 with no "Kernel driver in use" line. so I checked with the `nvidia-prime` package to check my graphics mode:

```
$ prime-select query
intel
```

This is a hybrid graphics laptop, and it was in Intel-only mode. In that mode `nvidia-prime` writes `/usr/lib/modprobe.d/blacklist-nvidia.conf`, which contains `alias nvidia off`. Trying to load the module by hand produces an error that makes sense with that in mind:

```
$ sudo modprobe -v nvidia
modprobe: ERROR: could not insert 'off': Unknown symbol in module, or unknown parameter
```

The fix:

```bash
sudo prime-select on-demand
sudo reboot
```

`on-demand` keeps the desktop on the Intel GPU and leaves the NVIDIA card available for compute (my LLM), which is what I wanted. After the reboot, `nvidia-smi` listed the T1200 with 4096 MiB.

## Picking a model

### Working with a 4 GB GPU limit

I started by trying to find a model that could fully fit on the 4 GB GPU. With that constraint, the options I looked at were:

- `qwen2.5-coder:3b` (1.9 GB): code-tuned, fits entirely on the GPU.
- `qwen3:4b` (2.5 GB): newer and general-purpose, also fits.
- `qwen2.5-coder:1.5b` (986 MB): probably only good for editor autocomplete.

### The big jump from 2.5 to 3

When looking at 2.5 versus 3, the big concerns were:

- `qwen3-coder` only ships in 30b and 480b sizes in the Ollama library, whereas `qwen2.5-coder` has smaller variants like 3b and 1.5b.
- The general `qwen3:4b` could be ok for general purpose chat, and while [one paper](https://arxiv.org/pdf/2509.17489) put Qwen3-4B ahead of the general Qwen2.5-7B on direct-prompt coding, I didn't find a head-to-head comparison of the general qwen3 versus the coder variant.
- For editor autocomplete, the older coder family is trained for fill-in-the-middle and the newer agent-focused models are not. [A completion study](https://arxiv.org/pdf/2605.04894) has Qwen2.5-Coder-3B well ahead of a much larger Qwen3 agentic model on infilling.

### What 62 GB of system RAM put back on the table

Doing some testing, I was able to see that even if I used more than the 4 GB on the GPU, the system RAM could handle it without too much slowdown. `qwen3-coder:30b` is an 18 GB mixture-of-experts model with about 3B parameters active per token. It can't fit on the GPU alone, but it fits in RAM with room to spare. So I pulled the different models and ran simple tests:

```bash
ollama pull qwen2.5-coder:3b
ollama pull qwen3-coder:30b
ollama run qwen3-coder:30b --verbose "Write a bash function that retries a command up to 5 times with exponential backoff."
ollama ps
```

| Model | Context | Eval rate | `ollama ps` processor |
|---|---|---|---|
| `qwen2.5-coder:3b` | 4,096 | 26.45 tokens/s | 100% GPU |
| `qwen3-coder:30b` | 4,096 | 24.66 tokens/s | 7%/93% CPU/GPU |
| `qwen3-coder:30b` | 16,384 | 23.10 tokens/s | 14%/86% CPU/GPU |

The 30B model is nearly as fast as the 3B one.

### Interpreting `ollama ps`

`ollama ps` reported the 30B model as 2.8 GB and 93% GPU. That is not 93% of the model. `ollama list` showed 18 GB on disk, `nvidia-smi` showed about 2.6 GB on the card, and `free -h` showed `buff/cache` jump from 2.4 GB to 30 GB. The service log provided more details:

```bash
journalctl -u ollama --no-pager | grep -iE 'offload|layers' | tail -n 20
```

```
filling dense-only layers back-to-front:
  - CUDA0 (NVIDIA T1200 Laptop GPU): 49 layers,   1767 MiB used
converting dense-only layers to full layers ... with overflow to next device/system memory:
  - CUDA0 (NVIDIA T1200 Laptop GPU): 49 layers (46 overflowing),   2513 MiB used
llama_kv_cache: size =  384.00 MiB (  4096 cells,  48 layers ...
```

This makes it look like the shared part of every layer goes on the GPU, and the bulky expert weights for 46 of the 49 layers stay in system RAM as file cache. Since only a few experts fire per token, the CPU's share of the work is small. The "93%" is a share of the 2.8 GB that Ollama allocated itself.

Two consequences. The RAM is borrowed, not reserved, so a heavy Docker stack running alongside could evict it. And the log gives a planning number: 384 MiB of context cache per 4,096 tokens for this model.

### Testing the outputs

Both models answered the retry prompt, and I ran what they wrote. The 3B version broke on arguments with spaces and slept 16 seconds after the final failure. The 30B version was better structured, then chose to add an "advanced" version that captured the command before parsing its own flags, which caused its usage example to fail on every attempt. Bigger was better, but far from perfect with our tiny context window.

## Adjusting the context window

Ollama [picks its default context from VRAM](https://docs.ollama.com/context-length): 4K below 24 GiB. That is too small for any realistic coding work, and the same page recommends at least 64,000 tokens for agents. For this model that works out to roughly 6 GB of context cache.

Inside `ollama run`, `/set parameter num_ctx 16384` changes it for the session. To make it persist, I added a named model with a [Modelfile](https://docs.ollama.com/modelfile):

```bash
mkdir -p ~/ollama
cat > ~/ollama/Modelfile.coder <<'EOF'
FROM qwen3-coder:30b
PARAMETER num_ctx 16384
SYSTEM You are a concise coding assistant in a terminal. Prefer short answers and working code. Say so when you are unsure.
EOF
ollama create coder -f ~/ollama/Modelfile.coder

cat > ~/ollama/Modelfile.coder-agent <<'EOF'
FROM qwen3-coder:30b
PARAMETER num_ctx 32768
EOF
ollama create coder-agent -f ~/ollama/Modelfile.coder-agent
```

`coder` is for terminal chat with `ollama run coder`. `coder-agent` is for the agent below. Neither downloads the weights again. Run the `--verbose` test against `coder-agent` and compare the eval rate before trying to go too much further.

## Giving the model a filesystem: Pi in a container

For file access within an agent harness I used [Pi](https://docs.ollama.com/integrations/pi), a minimal terminal coding agent with four tools (read, write, edit, bash) and a short system prompt.

Pi's docs say isolation has to added on outside of Pi itself, so I followed their [plain Docker pattern](https://pi.dev/docs/latest/containerization) and adapted it for a local Ollama.

The image:

```dockerfile
FROM node:24-bookworm-slim
RUN apt-get update \
 && apt-get install -y --no-install-recommends bash ca-certificates git ripgrep
RUN npm install -g --ignore-scripts @earendil-works/pi-coding-agent
WORKDIR /workspace
ENTRYPOINT ["pi"]
```

```bash
docker build -t pi-sandbox -f ~/pi-sandbox/Dockerfile.pi ~/pi-sandbox
```

`~/pi-sandbox/agent/models.json` points Pi at Ollama and gives it the details about the model:

```json
{
  "providers": {
    "ollama": {
      "baseUrl": "http://127.0.0.1:11434/v1",
      "api": "openai-completions",
      "apiKey": "ollama",
      "models": [
        {
          "id": "coder-agent",
          "contextWindow": 32768,
          "maxTokens": 4096
        }
      ]
    }
  }
}
```

`~/pi-sandbox/agent/settings.json` selects it and shrinks compaction to align with our context window:

```json
{
  "defaultProvider": "ollama",
  "defaultModel": "coder-agent",
  "compaction": {
    "enabled": true,
    "reserveTokens": 6000,
    "keepRecentTokens": 8000
  }
}
```

Pi [assumes](https://github.com/earendil-works/pi/blob/main/packages/coding-agent/docs/models-configuration.md) a 128,000-token window and 16,384 output tokens unless told otherwise, and by default it starts compacting when fewer than 16,384 tokens are free. Against a 16K model that leaves no working room at all, which is why the agent model config has the 32K token window. The 6000 and 8000 are my scaled-down starting values.

The launcher, `~/pi-sandbox/pi-box`:

```bash
#!/usr/bin/env bash
set -eu
if [ "$PWD" = "$HOME" ] || [ "$PWD" = "/" ]; then
  echo "Refusing to mount $PWD. cd into a single project folder first." >&2
  exit 1
fi
exec docker run --rm -it \
  --network host \
  --user "$(id -u):$(id -g)" \
  --cap-drop ALL \
  --security-opt no-new-privileges \
  -e HOME=/tmp \
  -e PI_CODING_AGENT_DIR=/pi-agent \
  -v "$PWD:/workspace" \
  -v "$HOME/pi-sandbox/agent:/pi-agent" \
  pi-sandbox "$@"
```

```bash
chmod +x ~/pi-sandbox/pi-box
alias pi='/home/brendon/pi-sandbox/pi-box' # I chose pi as the alias because I'm not using it for anything else
cd ~/code/some-project && pi
```

What each choice is for:

- **`-v "$PWD:/workspace"`** mounts only the folder I launch from. The guard at the top refuses my home directory and `/`.
- **`--user`** runs Pi as my user ID, so files it creates aren't owned by root.
- **`PI_CODING_AGENT_DIR`** keeps Pi's settings and sessions in `~/pi-sandbox/agent`, separate from any host Pi config.
- **`--network host`** is how the container reaches Ollama, which only listens on `127.0.0.1`.

Inside Pi, `!pwd` should print `/workspace` and `/model` should list `coder-agent`.

## What the sandbox does not do

- **It doesn't protect the project folder.** Writes go straight through to the host, including `.git`. Push or back up first, and/or consider using a git worktree.
- **It doesn't contain the network.** Host networking lets the agent reach the internet and anything listening on the laptop. Fixing that means changing how Ollama listens, which I decided not to do for now.
- **It doesn't make 32K stretch very far.** That is half of what Ollama recommends for agents. Expect it to lose the thread in long sessions.

## Takeaways

- On a hybrid-graphics laptop, run `prime-select query` before investigating drivers.
- VRAM is not the whole story. A mixture-of-experts model with plenty of system RAM behind it can run well on a small card.
- Don't trust the `ollama ps` percentage on its own. Cross-check with `nvidia-smi`, `free -h` and the service log.
- The default 4K context is the first thing to change, and a Modelfile is the way that works with every client.
- An agent can be somewhat locked down using a container with limited mounts.
- Never assume the model output is correct or safe to run. ALWAYS check the generated output and test it thoroughly.
