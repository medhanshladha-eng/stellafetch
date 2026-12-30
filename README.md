# stellafetch

A minimal, pure-Bash system fetch tool built for **stella.OS**—fast, lightweight, and completely free of heavy dependencies or background bloat.

Works out of the box on **Arch Linux**, **Debian/Ubuntu**, **ARM Linux**, and **Android (Termux)**.

---

## Features

- **Zero Bloat:** Pure Bash using standard coreutils (`awk`, `grep`, `uname`, `free`, `df`).
- **Cross-Platform (v1.0.1+):** Native support for x86_64, ARM, and Android via Termux.
- **Easy Configuration:** Includes `stella-config`, an interactive tool to pick your accent color, toggle info lines, and swap banners without editing config files by hand.
- **Custom Art:** Supports custom ASCII or Braille art banners via `art/stella.txt` or your own `.txt` files.

---

## Installation

### Arch Linux (AUR)

If you use an AUR helper like `yay` or `paru`, install it with one command:

```bash
yay -S stellafetch
```
*(or `paru -S stellafetch`)*

Once installed, you can run `stellafetch` and `stella-config` from anywhere in your terminal.

---

### Any Linux Distro (From Source)

1. **Clone the repository:**
   ```bash
   git clone https://github.com/medhanshladha-eng/stellafetch.git
   cd stellafetch
   ```

2. **Make the scripts executable:**
   ```bash
   chmod +x stellafetch stella-config
   ```

3. **(Optional) Make it available globally:**
   ```bash
   mkdir -p ~/.local/bin
   ln -sf "$(pwd)/stellafetch" ~/.local/bin/stellafetch
   ln -sf "$(pwd)/stella-config" ~/.local/bin/stella-config
   ```
   > **Tip for beginners:** If typing `stellafetch` says `command not found`, make sure `~/.local/bin` is in your `PATH` (add `export PATH="$HOME/.local/bin:$PATH"` to your `~/.bashrc` or `~/.zshrc`).

---

### Android (Termux)

1. Install `git` if you don't have it yet:
   ```bash
   pkg install git
   ```
2. Clone and run:
   ```bash
   git clone https://github.com/medhanshladha-eng/stellafetch.git
   cd stellafetch
   chmod +x stellafetch stella-config
   ./stellafetch
   ```

---

## Usage

Run `stellafetch` to display your system info:
```bash
stellafetch
```
*(If you didn't install globally, run `./stellafetch` inside the cloned folder.)*

### Customize Your Setup

Run the interactive configurator to change your accent color, pick a banner, or hide/show specific lines (OS, Kernel, CPU, Memory, Disk):
```bash
stella-config
```
Your preferences are automatically saved to `~/.config/stellafetch/config`.

### Temporary Banner Override

Want to test a different ASCII/Braille art file just once?
```bash
STELLAFETCH_ART=/path/to/your-art.txt stellafetch
```

---

## Project Layout

```text
stellafetch/
├── stellafetch       # Main fetch script
├── stella-config     # Interactive configurator
├── art/
│   └── stella.txt    # Default ASCII/Braille banner
└── README.md
```