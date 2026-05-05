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
