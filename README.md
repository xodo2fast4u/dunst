# Dunst Configuration

<p align="center">
  <a href="https://dunst-project.org/">
    <img src="https://img.shields.io/badge/dunst-notifications-2E8B57?style=for-the-badge" alt="Dunst" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/license-MIT-2E8B57?style=for-the-badge" alt="License: MIT" />
  </a>
  <a href="https://github.com/xodo2fast4u/dunst">
    <img src="https://img.shields.io/badge/status-active-2ECC71?style=for-the-badge" alt="Status: active" />
  </a>
</p>

A compact, dark Dunst configuration designed for a tidy desktop with readable
notifications, unobtrusive spacing and quick keyboard-free interaction.

> [!NOTE]
> This repository contains personal Dunst configuration only. It does not
> install Dunst or its optional desktop utilities.

## Overview

The configuration is stored in [dunstrc](dunstrc) and uses:

- A 350 px notification width with a 300 px maximum height
- Top-right placement with a 10 px desktop offset
- A maximum of five visible notifications
- Rounded 10 px notification corners
- JetBrainsMono NF with Papirus icons
- Separate low, normal and critical urgency styles
- Wofi as the action menu and `xdg-open` as the browser
- Mouse actions for closing or activating notifications

## Features

- **Progress bar support** with a 10 px height and rounded 5 px corners
- **Duplicate stacking** to reduce repeated notification noise
- **Age indicators** after notifications remain visible for 60 seconds
- **Sticky history** with up to 20 retained notifications
- **Urgency-aware colors** for low, normal and critical alerts
- **Configurable mouse actions** for current, action and close-all behavior
- **Icon scaling** from 32 px to 48 px
- **XWayland compatibility** disabled by default

## Requirements

Install Dunst and the supporting tools used by this configuration:

| Tool                        | Purpose                    | Required            |
| --------------------------- | -------------------------- | ------------------- |
| Dunst                       | Notification daemon        | Yes                 |
| JetBrainsMono NF            | Notification font          | Recommended         |
| Papirus icon theme          | Notification icons         | Recommended         |
| Wofi                        | Notification action menu   | For `dmenu` actions |
| `xdg-open`                  | Opening notification links | For browser actions |
| `libnotify` / `notify-send` | Testing notifications      | Recommended         |

### Arch Linux

```bash
sudo pacman -S dunst libnotify jetbrainsmono-nerd papirus-icon-theme wofi
```

### Debian or Ubuntu

```bash
sudo apt install dunst libnotify-bin fonts-jetbrains-mono papirus-icon-theme wofi
```

Package names vary by distribution and release. `notify-send` is available
through `libnotify-bin` on Debian-based systems in many releases.

### Fedora

```bash
sudo dnf install dunst libnotify jetbrains-mono-fonts-all papirus-icon-theme wofi
```

## Installation

Clone the repository:

```bash
git clone https://github.com/xodo2fast4u/dunst.git
cd dunst
```

Dunst reads configuration from `~/.config/dunst/dunstrc`. Create the directory
and copy the file:

```bash
mkdir -p ~/.config/dunst
cp dunstrc ~/.config/dunst/dunstrc
```

To keep the repository as the source of truth, create a symbolic link instead:

```bash
mkdir -p ~/.config/dunst
ln -sf "$(pwd)/dunstrc" ~/.config/dunst/dunstrc
```

Restart Dunst after the first installation:

```bash
killall dunst
dunst &
```

To reload the configuration on a running Dunst instance:

```bash
killall -s USR1 dunst
```

## Preview

Test all three urgency levels after installation:

```bash
notify-send "Low priority" "This notification expires after 4 seconds"
notify-send "Normal priority" "This notification expires after 6 seconds"
notify-send -u critical "Critical priority" "This notification stays until dismissed"
```

Test an action-enabled notification:

```bash
notify-send -A "open=Open" "Dunst action" "Choose an action"
```

You can also send markup:

```bash
notify-send -t 5000 "Dunst" "<b>Markup is enabled</b>\nNotification content"
```

## Configuration

The [dunstrc](dunstrc) file is divided into three main sections:

### Global behavior

The global section controls appearance and desktop behavior, including:

- Monitor selection and follow mode
- Notification dimensions and top-right positioning
- Progress bar layout
- Padding, spacing and separator appearance
- Font, markup and text formatting
- Icon position and icon size
- History length
- Wofi menu integration
- Browser integration
- Mouse button actions

### Experimental behavior

Per-monitor DPI scaling is disabled:

```ini
[experimental]
    per_monitor_dpi = false
```

### Urgency levels

| Urgency  | Background | Foreground | Timeout         |
| -------- | ---------- | ---------- | --------------- |
| Low      | `#141414`  | `#888888`  | 4 seconds       |
| Normal   | `#161616`  | `#cccccc`  | 6 seconds       |
| Critical | `#1e1e1e`  | `#f0f0f0`  | Until dismissed |

Critical notifications have both a foreground and frame color of
`#f0f0f0`, making them visually distinct without a timeout.

## Common customization

### Change placement

Set the notification corner and offset:

```ini
origin = top-right
offset = (10, 10)
```

Other supported origins include `top-left`, `bottom-right` and `bottom-left`.
Adjust the values to match your display layout and panel spacing.

### Change dimensions

```ini
width = 350
height = (0, 300)
notification_limit = 5
```

The first height value is the minimum height and the second is the maximum
height.

### Change mouse actions

```ini
mouse_left_click = close_current
mouse_middle_click = do_action, close_current
mouse_right_click = close_all
```

Available actions include `close`, `close_current`, `close_all`, `do_action`,
`open_url`, `context`, `history`, `invoke_default_action` and `none`.

### Change the font or icons

```ini
font = JetBrainsMono NF 10
icon_theme = Papirus
```

Replace both values with fonts and icon themes installed on the system.

### Change urgency colors

Each urgency section controls its own background, foreground and frame:

```ini
[urgency_normal]
    background = "#161616"
    foreground = "#cccccc"
    frame_color = "#242424"
    timeout = 6
```

Set `timeout = 0` for an urgency level that does not expire automatically.

## History

History is sticky and retains up to 20 notifications:

```ini
sticky_history = yes
history_length = 20
```

To view notification history or interact with remembered notifications, use
Dunst's configured controls in your desktop environment or window-manager
keybindings.

## Troubleshooting

### Dunst does not start

Validate the configuration and inspect Dunst output:

```bash
dunst -print
```

Stop the command with `Ctrl+C` after checking startup errors.

### Notifications do not appear

- Confirm Dunst is running: `pgrep dunst`
- Confirm desktop notifications are enabled
- Test with `notify-send "Test" "Hello"`
- Check whether another notification daemon is already running

### The font or icon theme is missing

If the font or icon theme is not installed, replace these values:

```ini
font = monospace 10
icon_theme = hicolor
```

List matching fonts with:

```bash
fc-list | grep -i "JetBrains"
```

### Wofi does not open

Confirm Wofi is installed and available:

```bash
which wofi
```

If it is unavailable, replace the `dmenu` command with another menu tool:

```ini
dmenu = /usr/bin/wofi --dmenu -p dunst
```

## Updating

Pull repository changes and relink or recopy the configuration:

```bash
git pull
cp dunstrc ~/.config/dunst/dunstrc
killall -s USR1 dunst
```

When using a symbolic link, a pull is sufficient, followed by the Dunst reload
command.

## Contributing

Contributions are welcome. Keep changes focused on Dunst behavior and preserve
the existing compact, dark style.

1. Fork the repository.
2. Create a feature branch:

   ```bash
   git checkout -b feature/dunst-change
   ```

3. Update [dunstrc](dunstrc) or this README.
4. Test the configuration with Dunst and `notify-send`.
5. Submit a pull request.

Useful validation steps:

```bash
dunst -print
notify-send "Configuration test" "This is a normal notification"
notify-send -u critical "Configuration test" "This is a critical notification"
```

## Support

For configuration problems:

- Open an issue in this repository
- Check the Dunst project documentation
- Include your Dunst version and desktop environment when reporting an issue

Useful diagnostics:

```bash
dunst -v
echo "$XDG_SESSION_TYPE"
```

## License

This project is licensed under the [MIT License](LICENSE).
