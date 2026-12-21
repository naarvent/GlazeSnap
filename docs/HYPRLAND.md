# Against Hyprland

The reference is a dwindle setup with `preserve_split`, everything else default.
The behaviour was read from Hyprland's source (v0.49.0).

## The same

| Hyprland | Here |
|---|---|
| A new window splits the one under the pointer, on the half the pointer is in | yes |
| A closed window's space goes to its sibling | yes, worked out from the sizes in the row |
| Splits are never turned on their own (`preserve_split`) | yes |
| A dragged tile floats at ~85 % and splits what it is dropped on | yes (`DRAG_SCALE`) |
| Right-drag resizes from the side you grab (`smart_resizing`) | yes, in steps of percent |
| The pointer follows keyboard focus | yes |
| `togglesplit` (SUPER+J) | `Alt+J` |
| SUPER+wheel over workspaces | `Alt+wheel` |
| SUPER+SHIFT+Q kills the process | `Alt+Shift+Q` |
| Scratch window (SUPER+B) | `Alt+B`, minimized in place of a special workspace |

## Not possible with GlazeWM 3.10.1 on Windows

- Animations when windows open, close or move. Only the drag is animated.
- Blur and a gradient border.
- A special workspace laid over the current one.
- Pseudotiling and `movetoroot`.
