# 🖥️ Omarchy Multi-Monitor Cheatsheet

## 🪟 Move Windows Between Monitors
- `Super + Shift + Ctrl + ←/→/↑/↓` → Send focused window to the monitor in that direction
- `Super + Shift + Alt + ←/→/↑/↓` → Send the whole workspace to the monitor in that direction
- `Super + drag` → Move a window with the mouse

## 🧭 Navigate Windows
- `Super + ←/→/↑/↓` → Focus window in that direction (crosses monitors at the edge)
- `Alt + Tab` / `Alt + Shift + Tab` → Next / previous window
- `Ctrl + Alt + Tab` → Focus next monitor
- `Ctrl + Alt + Shift + Tab` → Focus previous monitor
- `Super + Shift + ←/→/↑/↓` → Swap window with its neighbor

## 🗂️ Workspaces (1–10 per monitor)
- `Super + 1…0` → Switch to workspace on the focused monitor
- `Super + Shift + 1…0` → Move focused window to workspace
- `Super + Tab` / `Super + Shift + Tab` → Next / previous workspace
- `Super + Ctrl + Tab` → Former workspace

## ⚙️ Display Settings
- `Super + Ctrl + D` → Monitor panel (scale, resolution, position, rotation)
- `Super + Ctrl + Delete` → Toggle laptop display
- `Super + Ctrl + Alt + Delete` → Toggle laptop display mirroring
- `Super + /` / `Super + Alt + /` → Monitor scaling up / down

## 🔧 Commands
- `hyprctl monitors` → List monitors and positions
- `omarchy hyprland monitor scaling --monitor <name> <scale>` → Set scale
- `omarchy hyprland monitor internal [on|off|toggle]` → Laptop display
