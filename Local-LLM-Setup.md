# Set up a free local LLM

This page shows you how to run labrats with locally served LLMs.

**Pros/cons to know up front:**

- ✅ Free forever. No credit card. No usage limits.
- ✅ Private — papers and prompts never leave your machine.
- ✅ Works offline once set up.
- ⚠️ Slower than cloud models (a digest of 10 papers might take 1–2
  minutes vs. seconds on the cloud).
- ⚠️ Writing quality is rougher than frontier models. Plenty good for
  triage; less good for nuanced summaries.

We'll use **[Ollama](https://ollama.com)** — the easiest way to run
local models. It's free, open-source, and works on macOS, Windows,
and Linux.

> But we also support LiteLLM and LlamaBarn

---

## Part 1 — Install Ollama

1. Go to <https://ollama.com/download>.
2. Download the installer for your operating system.
3. Run the installer. It's a normal app installer — click through.
4. After installing, **launch Ollama** (it runs in the background).
   - **macOS:** you'll see a small llama icon in the menu bar.
   - **Windows:** an icon in the system tray near the clock.
   - **Linux:** the installer sets it up as a service.

To check it's running, open your Terminal / PowerShell and type:

```bash
ollama --version
```

You should see a version number. ✅

---

## Part 2 — Download a model

Ollama can run many different models. For `labrats`, we want one that's
**small enough to be fast** but **smart enough to read abstracts**. Good
starting choices:

| Model | Size | 
|---|---|
| `qwen3.5:9b` | ~6.6 GB | 
| `gemma4:e4b` | ~9.6 GB | 

You can find the full list of models [here](https://ollama.com/search).

> 💡 **Pik a model that's noticeably smaller than your RAM.

Download one (this is a one-time download):

```bash
ollama pull qwen3.5:9b
```

Watch the progress bar. When it finishes, test it:

```bash
ollama run qwen3.5:9b "Write one sentence about how cool rats are."
```

If you see a sensible English sentence — you're set. ✅

(Type `/bye` and press <kbd>Enter</kbd> to exit if Ollama drops you
into a chat prompt.)

---

## Part 3 — Tell labrats to use your local model

You have two ways to do this. Pick whichever you prefer.

### The easy way — through the labrats UI

1. Start the labrats web UI:

   ```bash
   labrats serve
   ```

   Your browser opens to `http://localhost:8485`.

2. Click the **Settings** button in the sidebar.
3. Open the **Models** tab.
4. In **Default model**, type the model name **exactly** as you
   pulled it — for example `qwen3.5:9b`.
5. Click **Save**.

That's it. labrats automatically detects that Ollama is running on
your computer and routes the model name to it.

> ✨ **You don't need to enter an API key.** API keys are only for
> cloud models. Leave that section empty.

### The file-editing way

Open `~/.config/labrats/settings.yaml` in any text editor and set:

```yaml
default_model: qwen3.5:9b
```

Save, and restart `labrats serve`.

---

## Part 4 — Run your first digest

You're ready. Continue to **[Your First Digest](Your-First-Digest)**.

---

## Tips and tricks

### Want to try several models?

Pull each one (`ollama pull <name>`) and switch between them in the
Settings → Models tab. You can even **assign different models to
different labrats** — for example, run the Postdoc Savant on a
larger, smarter model and the others on a fast one.

### Mixing local and cloud

You can use a local model as your default and override it for a
specific profile or persona via the Settings UI. The override chain
is: **persona → profile → CLI flag → settings → fallback**.

### My computer is sluggish during a run

That's normal — running an LLM uses a lot of CPU/GPU. Try a smaller
model, or run digests overnight with `labrats run`.

### Ollama uses a lot of disk space

Each model is 1–10 GB. List them with `ollama list`, remove ones you
don't use with `ollama rm <name>`.

---

## Other local model runners

labrats also auto-detects:

- **[LM Studio](https://lmstudio.ai)** 
- **[llama.cpp](https://github.com/ggerganov/llama.cpp)** 
- **[LlamaBarn](https://github.com/raymyers/llamabarn)** 

Any OpenAI-compatible local endpoint works. Just type the bare model
name in Settings → Models and labrats will find the running server.

---

## Trouble?

- **labrats says "model not found"** — make sure Ollama is running
  (look for the menu-bar / tray icon), and that you typed the model
  name exactly as in `ollama list`.
- **Runs are extremely slow** — try a smaller model. Or be patient —
  the first paper is always slowest while the model loads into memory.
- See **[Troubleshooting](Troubleshooting)** for more.
