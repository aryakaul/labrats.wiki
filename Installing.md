# Install on macOS

**You will need:**
- A Mac running macOS 12 (Monterey) or newer
- About 15 minutes
- An internet connection

---

## Part 1 — Open the Terminal

The "Terminal" is a Mac app that lets you type commands instead of
clicking.

1. Press <kbd>⌘ Cmd</kbd> + <kbd>Space</kbd> to open Spotlight Search.
2. Type **Terminal** and press <kbd>Return</kbd>.
3. A window with a blinking cursor appears. **You should say "I'm in" when you do this.**

> 💡 Anything in a `monospaced grey box` below is a command. Copy the
> whole line, paste it into Terminal, and press <kbd>Enter</kbd>.
> If asked for your password, type it (you won't see characters as you
> type — that's normal) and press <kbd>Enter</kbd>.

---

## Part 2 — Install Homebrew

[Homebrew](https://brew.sh) is basically an App Store for 
command-line tools. We'll use it to install Python and a 
couple of helpers.

Paste this into Terminal and press <kbd>Enter</kbd>:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

It will ask for your password and tell you what it's about to do.
Press <kbd>Enter</kbd> to continue. Installation takes 5–10 minutes.

When it finishes, it'll print **two more commands** at the bottom
(under a "Next steps" heading) that look like this:

```
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

**Copy and run those two lines** exactly as they appear in your
Terminal. (The exact path depends on your Mac.)

Verify it worked:

```bash
brew --version
```

You should see something like `Homebrew 5.x.x`. ✅

---

## Part 3 — Install Python and pipx

Now use Homebrew to install **Python** (the language labrats is written
in) and **pipx** (a tool that installs Python apps cleanly):

```bash
brew install python pipx
pipx ensurepath
```

Close the Terminal window and open a new one (this picks up the
changes from `pipx ensurepath`).

Verify:

```bash
pipx --version
```

You should see a version number. ✅

---

## Part 4 — Install labrats

```bash
pipx install labrats
```

This downloads `labrats` and its dependencies. Takes a minute.

Verify:

```bash
labrats --help
```

You should see a list of commands (`init`, `serve`, `run`, …). ✅

---

## Part 5 — First-time setup

```bash
labrats init
```

This creates a folder at `~/.config/labrats/` with sensible defaults
(some example topic profiles, the five default labrats, and an empty
settings file).

---

## Part 6 — Pick an engine

Now pick how labrats should read papers:

- **Free local model (recommended):** continue to
  **[Local LLM Setup](Local-LLM-Setup)**.
- **Cloud model (OpenAI / Anthropic / etc.):** continue to
  **[Your First Digest](Your-First-Digest)** — it covers adding your
  API key.

---

## Trouble?

- `command not found: brew` after installing Homebrew → make sure
  you ran the two `eval` lines from Part 2 and opened a fresh
  Terminal window.
- `command not found: labrats` after `pipx install` → run
  `pipx ensurepath`, then close and reopen Terminal.
- See **[Troubleshooting](Troubleshooting)** for more.


# Install on Linux

If you're on Linux, you probably know your way around a terminal — so
this is the short version.

**Requirements:**
- Python 3.11 or newer
- `pipx`

---

## Install Python and pipx

**Debian / Ubuntu:**

```bash
sudo apt update
sudo apt install -y python3 python3-pip pipx
pipx ensurepath
```

**Fedora:**

```bash
sudo dnf install -y python3 python3-pip pipx
pipx ensurepath
```

**Arch:**

```bash
sudo pacman -S python python-pipx
pipx ensurepath
```

Re-source your shell (`exec $SHELL`) or open a fresh terminal.

---

## Install labrats

```bash
pipx install labrats
labrats init
labrats --help
```

Config lives at `$XDG_CONFIG_HOME/labrats` (defaults to
`~/.config/labrats/`).

---

## Next

- **Free local model:** [Local LLM Setup](Local-LLM-Setup).
- **Cloud model:** [Your First Digest](Your-First-Digest).
- **Trouble:** [Troubleshooting](Troubleshooting).

# Install on Windows

A complete walkthrough for Windows users.

**You will need:**
- Windows 10 or 11
- About 15 minutes
- An internet connection

> ℹ️ This guide uses **PowerShell**, which is built into Windows. You
> don't need to install anything special to use it.

---

## Part 1 — Open PowerShell

1. Press the <kbd>Windows</kbd> key.
2. Type **PowerShell**.
3. Click **Windows PowerShell** in the results.

A blue window with a blinking cursor appears. **Now say "I'm in."**

> 💡 Anything in a `monospaced grey box` below is a command. Copy the
> whole line, paste it into PowerShell (right-click to paste), and
> press <kbd>Enter</kbd>.

---

## Part 2 — Install Python

The simplest way: download the official installer.

1. Open <https://www.python.org/downloads/> in your browser.
2. Click the big yellow **Download Python 3.x** button.
3. Run the installer when the download finishes.
4. **Important:** on the first installer screen, **tick the box
   "Add python.exe to PATH"** at the bottom. ✅
5. Click **Install Now** and let it finish.

**Close PowerShell and open a new one** so it picks up Python.

Verify:

```powershell
python --version
```

You should see `Python 3.11.x` or higher. ✅

---

## Part 3 — Install pipx

`pipx` installs Python apps cleanly without breaking your system
Python.

```powershell
python -m pip install --user pipx
python -m pipx ensurepath
```

**Close PowerShell and open a new one** so it picks up `pipx`.

Verify:

```powershell
pipx --version
```

You should see a version number. ✅

---

## Part 4 — Install labrats

```powershell
pipx install labrats
```

Takes a minute or two.

Verify:

```powershell
labrats --help
```

You should see a list of commands. ✅

---

## Part 5 — First-time setup

```powershell
labrats init
```

This creates a settings folder at
`C:\Users\<you>\AppData\Roaming\labrats\` with example topic profiles
and the five default labrats.

---

## Part 6 — Pick an engine

- **Free local model (recommended):** continue to
  **[Local LLM Setup](Local-LLM-Setup)**.
- **Cloud model (OpenAI / Anthropic / etc.):** continue to
  **[Your First Digest](Your-First-Digest)**.

---

## Trouble?

- `python is not recognized as an internal or external command` →
  you forgot to tick "Add python.exe to PATH" during the installer.
  Re-run the installer, choose **Modify**, and tick the box.
- `pipx: command not found` → run `python -m pipx ensurepath`,
  then close and reopen PowerShell.
- **Antivirus warnings on first run** are not unusual — labrats is
  open source; you can see all the code at
  <https://github.com/aryakaul/labrats>.
- See **[Troubleshooting](Troubleshooting)** for more.
