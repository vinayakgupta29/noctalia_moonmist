# Noctalia MoonMist

A calm, low-contrast color scheme for Noctalia inspired by twilight skies, muted moonlight, and long coding sessions.

MoonMist blends desaturated blues, soft violets, subtle greens, and neutral grays to create a visually balanced environment that reduces eye strain while maintaining clear syntax and terminal readability.

## Features

* 🌙 Carefully tuned dark and light variants
* 🎨 Consistent Material-inspired application palette
* 💻 Terminal colors optimized for long development sessions
* 📖 High readability with soft contrast ratios
* 🔵 Muted blue-gray primary accents
* 🟣 Gentle violet and cyan highlights
* 🌱 Subtle green tones for success and status indicators

## Preview

![1](./screenshots/2026-06-15-183219_hyprshot.png)
![2](./screenshots/2026-06-15-183237_hyprshot.png)
![3](./screenshots/2026-06-15-183248_hyprshot.png)


---

## Installation

### Automatic Installation

Clone the repository and run the installer:

```bash
chmod +x install.sh
./install.sh
```

The installer will create the required directory and copy the color scheme to:

```text
~/.config/noctalia/colorschemes/MoonMist
```

### Manual Installation

Create the color scheme directory:

```bash
mkdir -p ~/.config/noctalia/colorschemes/MoonMist
```

Copy the theme file:

```bash
cp MoonMist.json ~/.config/noctalia/colorschemes/MoonMist/
```

---

## Color Philosophy

MoonMist was designed around three principles:

### Comfort

Avoid harsh blacks and overly saturated colors that can become distracting during extended use.

### Clarity

Preserve distinction between syntax groups, terminal states, and UI surfaces without relying on excessive contrast.

### Consistency

Provide a unified visual language across:

* Application surfaces
* Terminal environments
* Interactive states
* Status indicators
* Selection and cursor feedback

---

## Palette Highlights

| Role            | Color     |
| --------------- | --------- |
| Primary         | `#8FA1B3` |
| Secondary       | `#7F8D9C` |
| Tertiary        | `#8BA39A` |
| Surface         | `#1A1C21` |
| Surface Variant | `#23262D` |
| Error           | `#C98B93` |

### Terminal Accents

| Color   | Value     |
| ------- | --------- |
| Blue    | `#8097B0` |
| Cyan    | `#87A8A0` |
| Magenta | `#9A93B3` |
| Green   | `#8EA58D` |
| Yellow  | `#B5A27F` |
| Red     | `#BB8B92` |

---

## Structure

```text
MoonMist/
├── MoonMist.json
├── install.sh
└── screenshots/
    ├── dark.png
    ├── light.png
    └── terminal.png
```

---

## License

GPL v3.0 License


---

Made with ^ w ^ and far too many terminal windows.

