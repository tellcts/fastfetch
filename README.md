# Fastfetch Config

A Fastfetch configuration for Kubuntu and KDE, featuring rounded grouped panels, custom field formats, and a color palette.

![Fastfetch preview](preview.png)

## Features

- Three rounded groups: `Windows`, `Hardware`, and `Desktop`
- Custom formatting for system, hardware, and desktop information
- Fixed 76-column layout, recommended for terminals at least 120 columns wide
- An 8-color terminal gradient palette

## Usage

Requirements:

- Fastfetch 2.57.1 or newer
- A 256-color terminal
- A Nerd Font, preferably JetBrainsMono Nerd Font Mono

Clone and install:

```bash
git clone https://github.com/tellcts/fastfetch.git
mkdir -p ~/.config/fastfetch
cp fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc
```

Run:

```bash
fastfetch
```

Fastfetch automatically loads `~/.config/fastfetch/config.jsonc`.

## Customization

- Edit `modules` to change groups, entries, and their order.
- Edit each module's `format` string to customize its output.
- Use color markers such as `{#32}`, `{#33}`, `{#36}`, and `{#90}`.
- If you change the panel width, update the spaces, `D` values, and border lengths in `display.constants` together.

Tested with Kubuntu 26.04 and Fastfetch 2.57.1.
