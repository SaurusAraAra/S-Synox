
---

# ✨ S-Synox: Premium Terminal Branding for Termux

---

Transform your Termux shell into a personalized, aesthetic command center with **S-Synox** — a modular setup featuring custom headers, ZSH themes, logo art, and interactive menus.
## 🚀 Features

- 🎨 **Custom Logo & Title**: Display ASCII art logos and figlet-rendered titles with color gradients.
- 🧠 **Smart ZSH Setup**: Oh-My-Zsh integration with plugin manager and theme selector.
- 🧩 **Interactive Menus**: Powered by `fzf` and `gum` for intuitive selection.
- 🛠️ **One-Tap Setup**: Install all dependencies and configure your shell in minutes.
- 🧾 **Aliases & Enhancements**: Modern replacements for `ls`, `cat`, and more using `eza`, `bat`, `logo-ls`.

## Preview of after setup completed..
![Project Banner](doc/ssynox.jpg)

---

## 📦 Requirements

Make sure the following packages are installed:

```bash
pkg install curl fd figlet ruby boxes gum bat logo-ls eza zsh timg fzf
gem install lolcat
```

## 🧑‍💻 Installation

1. `apt update && yes | apt upgrade && apt update && apt install git fzf -y`
2. `git clone https://github.com/Saurus/S-Synox.git`
3. `cd S-Synox/`
4. `ls`
5. `bash s-synox.sh`
6. after complete all processing just --open new session-- or `source ~/.zshrc`

This script will:

- Install required packages
- Set up ZSH and Oh-My-Zsh
- Apply custom fonts and themes
- Configure `.zshrc`, `.profile`, and `.aliases`

## 🛠️ Troubleshooting

**Termux Force Close Issue**  
If you're experiencing Termux force closing after installing S-Synox:

> 🔧 **Fix**:  
Navigate to the project root directory and run:
```bash
git pull
bash s-synox.sh
```
This will update the files and re-run the setup to resolve any compatibility issues.

## 🧭 Usage

After installation, use the following commands:

| Command     | Description                  |
|------------|------------------------------|
| `ssynox`  | Launch interactive setup     |
| `clogo`    | Change logo                  |
| `ctitle`   | Set custom header title      |
| `ctpro`    | Switch `termux.properties`   |
| `cztheme`  | Change ZSH theme             |

## 🖼️ Preview

```bash
figlet -f pixelfont "S-Synox" | lolcat
```

![Demo Preview](https://user-images.githubusercontent.com/demo-placeholder.png) <!-- Replace with actual screenshot if available -->

## 🧙‍♂️ Customization

- Logos stored in `~/.config/ssynox/logo`
- Themes in `~/.oh-my-zsh/custom/themes`
- Config file: `~/.config/ssynox/ssynox.cfg`

You can edit these manually or use the interactive menu.

### Widgets (ZSH)
- `Alt+T`: Insert file path
- `Alt+C`: Change directory
- `Ctrl+R`: Search history

## 🧼 Uninstall

```bash
rm -rf ~/.config/ssynox ~/.oh-my-zsh ~/.zshrc ~/.profile ~/.aliases
```

## 📜 License

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

---

## S-Synox Wiki

[![Wiki](https://img.shields.io/badge/wiki-home-green.svg)](https://github.com/Saurus/S-Synox/wiki)

---

