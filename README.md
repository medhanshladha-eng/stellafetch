# stellafetch

Minimal, pure-Bash system fetch for **stella.os**.

No dependencies beyond coreutils — just clear the screen, optionally print ASCII art, and show OS / kernel / CPU / memory / disk.

## Install

```bash
git clone https://github.com/medhanshladha-eng/stellafetch.git
cd stellafetch
chmod +x stellafetch
```

Or drop `stellafetch` somewhere on your `PATH`.

## Usage

```bash
./stellafetch
```

Custom banner (falls back to `$HOME/.config/neofetch/art/vaga.txt` if unset; skipped if missing):

```bash
STELLAFETCH_ART=/path/to/art.txt ./stellafetch
```

An example banner lives at `art/stella.txt`.
