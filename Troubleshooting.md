# Troubleshooting

Common issues and how to fix them. If you're stuck on something not
listed here, please [open an issue](https://github.com/aryakaul/labrats/issues).

---

## Installation

### `command not found: labrats`

After `pipx install labrats`, your shell can't find the `labrats`
command. Fix:

```bash
pipx ensurepath
```

Then **close your Terminal / PowerShell window and open a new one.**

### `command not found: pipx`

Same fix — `python -m pipx ensurepath` (or `pipx ensurepath`), then
new Terminal window.

### `command not found: brew` (macOS)

Homebrew installed but isn't on your PATH. Re-run the two `eval`
lines that the Homebrew installer printed at the end. They look
like:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

### `python is not recognized` (Windows)

You forgot to tick **Add python.exe to PATH** during the installer.
Re-run the Python installer, choose **Modify**, and tick the box.
Then open a fresh PowerShell window.

### `pipx install labrats` fails with a build error

Make sure you have Python **3.11 or newer**:

```bash
python --version
```

If it's older, install a newer Python (see your OS install guide).

---

## Running labrats

### "No API key found" / "model not found"

labrats can't reach a model. Check, in order:

1. **Are you using a local model?** Make sure Ollama (or LM Studio)
   is running. Look for the menu-bar / system-tray icon. Run
   `ollama list` to confirm the model name matches what you put in
   Settings.
2. **Are you using a cloud model?** Make sure the API key is in
   Settings → Models → API keys, and the **Default model** field
   matches a model that provider offers (e.g. `gpt-4o-mini`,
   `claude-haiku-4-5`).
3. **Spelling.** `gpt-4o-mini` and `gpt4o-mini` are different. Use
   exact strings from your provider's docs.

### "No new preprints found"

labrats only re-fetches once per calendar day per profile. If you
ran it earlier today, there's nothing fresh to scrape. To force a
refresh, run `labrats init --force` (warning: this resets your
database) or wait until tomorrow.

If you've **never** seen any papers for a profile, your keyword /
category combo may be too narrow. Try removing some keywords or
ticking more categories.

### Runs are extremely slow with a local model

Normal. The first paper is always slowest because the model is
loading into memory. If it's still painful:

- Try a smaller model.
- Reduce **Max papers** in your profile to 3–5.
- Reduce the number of labrats per profile.
- Use a cloud model for the labrats whose quality matters most, and
  a local one for the rest.

### "Disputed" badge on every paper

Either your labrats genuinely disagree (which is the point!) or your
LLM is producing inconsistent scores. Local models are more prone to
this than cloud models. Solutions:

- Try a bigger model.
- Edit the **persona prompt** (Settings → Profiles → your profile)
  to anchor scores more firmly.

### The web UI doesn't open

`labrats serve` runs at `http://localhost:8485` by default. Open
that URL manually in your browser. If something else is using port
8485, run with a different port: `labrats serve --port 8486`.

### "Address already in use"

Another labrats is already running. Either use it (visit
`localhost:8485`) or kill the existing process. On macOS / Linux:

```bash
lsof -ti:8485 | xargs kill
```

On Windows:

```powershell
Get-NetTCPConnection -LocalPort 8485 | Select-Object -ExpandProperty OwningProcess | ForEach-Object { Stop-Process -Id $_ }
```

---

## Configuration

### "Where are my settings stored?"

- **macOS / Linux:** `~/.config/labrats/`
- **Windows:** `C:\Users\<you>\AppData\Roaming\labrats\`

Inside you'll find:

- `settings.yaml` — API keys, default model, auto-run
- `topics.yaml` — your profiles
- `personas/*.yaml` — one file per labrat

You can edit these by hand if you prefer; the UI just edits them for
you.

### "I broke my config and want to start over"

```bash
labrats init --force
```

⚠️ This **deletes your database** of seen papers and resets configs
to the bundled defaults. API keys in `settings.yaml` are preserved.

---

## Updating

### Update to a newer labrats

```bash
pipx upgrade labrats
```

### Update to a specific version

```bash
pipx install --force labrats==1.0.0
```

---

## Still stuck?

- Re-read the relevant section of the wiki.
- Check the [GitHub issues](https://github.com/aryakaul/labrats/issues)
  in case someone else hit the same thing.
- Open a new issue. Include:
  - Your operating system and version
  - Your Python version (`python --version`)
  - Your labrats version (`labrats --version`)
  - The exact command you ran
  - The full error message
