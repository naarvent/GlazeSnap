# Tiling

A new window splits the one **under the mouse** and takes the half the pointer
is in, as in Hyprland ([what matches and what does not](HYPRLAND.md)). `Alt+Enter`,
`Alt+S` and `Alt+E` focus it before launching; anything opened another way is
moved there once it appears. To add your own launch key, give it a
`~$!key:: FocusUnderPointer()` line in `glaze-mouse.ahk`.

[← back to the README](../README.md)

## The problem

GlazeWM splits in one direction until you tell it otherwise. Open four windows
and you get four columns. What komorebi, bspwm and i3's default behaviour give
you instead is a **binary partition**: each new window halves the space of the
one it lands next to, along that space's longer side.

Native BSP has been [requested since 2024](https://github.com/glzr-io/glazewm/issues/678),
opened by the maintainer, tagged `help wanted`, still unimplemented.

## The trick

The same one sway's `autotiling` script uses.

GlazeWM inserts every new window as a **sibling of the focused one**, following
the tiling direction of the parent container. That direction is settable at
runtime. So: before each insertion, set it from the shape of the focused window.

```js
const wanted = focused.width > focused.height ? 'horizontal' : 'vertical';
```

Wide window, split it left/right. Tall window, split it top/bottom. Repeat, and
what falls out is a binary partition of the screen — without patching GlazeWM.

The daemon does this on `focus_changed` and `window_managed`, so the direction is
always correct *before* the next window arrives.

`Alt+J` is still there as a manual override when you want the other axis.

## Halves, not thirds

When the direction already matches, GlazeWM adds the new window to the row and
shares it out equally: three thirds where `dwindle` makes a half and two
quarters. The daemon notices and gives the new window half of its neighbour's
size instead, leaving the others as they were.

## Splits stay put

Closing a window never turns a split, like `preserve_split` in Hyprland. What
you arranged stays arranged; `Alt+J` turns a split by hand.

## Dragging

A dragged window leaves the layout, and on release halves the window under the
pointer along its longer side, taking the half the pointer is in. So dropping
into the left part of a wide window puts it to the left, and into the bottom of
a tall one puts it underneath. See [Mouse](MOUSE.md).

## What it cannot do

**Pseudotiling** — Hyprland's `pseudo`. GlazeWM's tree only knows "this window
fills this rectangle"; there is no notion of a natural size smaller than the
slot. The nearest thing is floating the window with `Alt+F`.

**Changing the direction of existing siblings.** Setting a direction when a
container already has siblings wraps the focused window in a *new* split
container instead of reorienting the existing ones. That is why the layout is
built by setting the direction before insertion rather than by rearranging
on the fly.

## Watching it work

```powershell
Get-Content ~\.glzr\glazewm\autotiling.log -Wait -Tail 20
```

```
focus_changed: "Terminal" 951x1032 — vertical -> horizontal
window_managed+focus_changed: "Terminal" 951x513 — horizontal -> vertical
drop: 1f3a after 9c2e, horizontal
```

Each line is one decision: the event that triggered it, the focused window with
its dimensions, and the direction change. If the layout ever looks wrong, this
tells you what the daemon thought at the time.
