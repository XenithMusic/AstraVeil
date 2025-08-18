# AstraVeil

>*A window manager which uses the Liquid Glass design philosophy.
>Tiling and scroll-able windows are planned, with options to disable both or either one respectively if they do not fit to your liking.*

> [!CAUTION]
>As this project is a HEAVY WIP, it is not recommended to daily drive or use on unstable systems, many bugs and/or glitches may and probably WILL occur, and ruin your experience for certain apps or overall (or make it funnier, depending on who you are)

> [!IMPORTANT]
>Since Apple has already came up with the "Liquid Glass" design for iOS 26/MacOS Tahoe, It is best for us to NOT call our design that, to prevent legal trouble in the future

> [!IMPORTANT]
>The Scrolling feature was inspired by Niri and similar WM's
The Tiling feature was inspired by i3wm and hyprland + similar WM's
>Please check out both of them and support them accordingly if you like the idea/feature set from them!

### Configuring

## `glass: ...;`
> bool

Toggles the glass shader.
## `arrange: ...;`

> enum

###### `arrange: tile;`
Windows are arranged as they are in i3wm or hyprland; no arranged windows will overlap with any others.
###### `arrange: float;`
Windows are not automatically arranged; they can be dragged around freely.
###### `arrange: scroll;`
Windows are arranged as they are in niri; No arranged windows will overlap with any others, windows will take up the entire vertical or horizontal width of the screen, and you can scroll along it.

Configuration:
enum `arrange.direction` (default: `horizontal`)
- `vertical` (You can scroll vertically)
- `horizontal` (You can scroll horizontally)
###### `arrange: tabs;`
One window per workspace, and new windows are added as tabs to said window.

Configuration:
bool `arrange.autofocus` (default: `true`)
- `true` Automatically focus new windows.
- `false` Do not automatically focus new windows.
