# stellafetch

Minimal, pure-Bash system fetch tool for **stella.OS**—built for lean setups without heavy dependencies or daemon bloat.

## Features

- Zero runtime dependencies beyond standard coreutils (`awk`, `grep`, `uname`, `free`, `df`).
- Optional Braille/ASCII banner (`art/stella.txt`) with user/repo overrides.
- Interactive Bash configurator (`stella-config`) for accent color, banner path, and module toggles.
- Works directly from a cloned directory or via `PATH` symlink.

## Install

```bash
git clone https://github.com/medhanshladha-eng/stellafetch.git
cd stellafetch
chmod +x stellafetch stella-config
```

Optional: expose `stellafetch` globally:

```bash
mkdir -p ~/.local/bin
ln -sf "$(pwd)/stellafetch" ~/.local/bin/stellafetch
```

## Usage

```bash
./stellafetch
```

Configure colors, banner, and displayed fields (writes to `~/.config/stellafetch/config`):

```bash
./stella-config
```

Override the banner for a single run (falls back to `~/.config/stellafetch/art/stella.txt`, then `art/stella.txt` inside the repo):

```bash
STELLAFETCH_ART=/path/to/art.txt ./stellafetch
```

## Layout

```text
stellafetch/
├── stellafetch
├── stella-config
├── art/
│   └── stella.txt
└── README.md
```