# stellafetch

Minimal, pure-Bash system fetch tool for **stella.OS**—built for lean setups across Linux, ARM, and Android (Termux) without heavy dependencies or daemon bloat.

## Features

- **Zero heavy dependencies:** Runs on standard coreutils (`bash`, `awk`, `grep`, `uname`, `free`, `df`).
- **Cross-platform:** Works on x86_64 Linux, ARM Linux, and Android via **Termux** (with automatic `getprop` CPU/OS and `$HOME` disk fallbacks).
- **Custom banners:** Optional Braille/ASCII banner (`art/stella.txt`) with user and per-run overrides.
- **Interactive configurator:** Built-in `stella-config` script to pick accent colors, banner path, and visible modules.
- **Portable:** Run directly from the cloned folder or symlink into your `PATH`.

## Install

### Arch Linux (AUR)

> **Status:** Coming soon — new AUR account registrations are temporarily paused. Use the manual install below in the meantime.

Once the package is live, you will be able to install it with your preferred AUR helper:

```bash
yay -S stellafetch
```

### Linux (Any Distro / Manual)

1. Clone the repository and make the scripts executable:

   ```bash
   git clone [https://github.com/medhanshladha-eng/stellafetch.git](https://github.com/medhanshladha-eng/stellafetch.git)
   cd stellafetch
   chmod +x stellafetch stella-config
   ```

2. *(Optional)* Make `stellafetch` and `stella-config` available globally:

   ```bash
   mkdir -p ~/.local/bin
   ln -sf "$(pwd)/stellafetch" ~/.local/bin/stellafetch
   ln -sf "$(pwd)/stella-config" ~/.local/bin/stella-config
   ```

   > **Beginner tip:** If running `stellafetch` says `command not found`, make sure `~/.local/bin` is in your `PATH` (or just run `./stellafetch` from inside the cloned folder).

### Android (Termux)

1. Install Git and Bash if you haven't already:

   ```bash
   pkg update && pkg install -y git bash
   ```

2. Clone and run:

   ```bash
   git clone [https://github.com/medhanshladha-eng/stellafetch.git](https://github.com/medhanshladha-eng/stellafetch.git)
   cd stellafetch
   chmod +x stellafetch stella-config
   ./stellafetch
   ```

   > **Note:** On older Termux installs, if `./stellafetch` gives a `bad interpreter` error, run `termux-fix-shebang stellafetch stella-config` once.

## Usage

Run the fetch script:

```bash
./stellafetch
```

*(Or just `stellafetch` if you linked it into `~/.local/bin`.)*

Configure colors, banner art, and displayed modules (saves to `~/.config/stellafetch/config`):

```bash
./stella-config
```

Override the banner for a single run (otherwise checks `~/.config/stellafetch/art/stella.txt`, then `art/stella.txt` inside the repo):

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