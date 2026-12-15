# Focus Under Cursor on Overview Exit

Focus the window under your cursor when exiting GNOME Overview — just like macOS Mission Control.

![Thumbnail](screenshots/thumbnail.png)

## What It Does

**The Problem:** GNOME always returns focus to the previously focused window when you exit Overview, even if your cursor is somewhere else.

**The Solution:** This extension focuses whatever window your cursor is pointing at when you close Overview.

## How It Works

| Your Action | Result |
|-------------|--------|
| Hover a window thumbnail → Close Overview | That window gets focus ✅ |
| Swipe over a window thumbnail with a touchpad gesture | That window gets focus ✅ |
| No thumbnail hovered → Close Overview | The window at the cursor's position gets focus ✅ (turn this off in Settings to keep focus unchanged) |

## Installation

### Option 1: extensions.gnome.org (Recommended)

Install from the official GNOME Extensions site:
https://extensions.gnome.org/extension/9578/focus-under-cursor-on-overview-exit/

### Option 2: One-Line Install

```bash
curl -fsSL https://raw.githubusercontent.com/dalpat/focus-under-cursor/main/install.sh | bash
```

### Option 3: Manual Install

```bash
git clone https://github.com/dalpat/focus-under-cursor.git
cd focus-under-cursor
./install.sh
```

**Note:** On Wayland, log out and back in. On X11, press `Alt+F2`, type `r`, press Enter.

## Settings

Open settings with:
```bash
gnome-extensions prefs focus-under-cursor@extension
```

### Available Options

**Focus window under cursor when no preview was hovered**

Controls what happens when you close Overview without hovering a window preview. A preview only counts as hovered after you move the pointer onto it (or swipe over it with a gesture).

- **ON** (default): The window at the cursor's position on screen gets focus.
- **OFF**: Focus stays on the window that was active before you opened Overview.

**Example:** You open Overview with the Super key and close it again without moving the mouse:
- Setting **ON**: The window under the cursor gets focus.
- Setting **OFF**: Focus stays where it was.

## Compatibility

Works with GNOME Shell 45, 46, 47, 48, 49, 50, and 51.

## License

GPL-2.0-or-later
