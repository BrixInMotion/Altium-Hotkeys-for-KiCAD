# KiCad 10: Altium-Style Keyboard Shortcuts

The file `user.hotkeys` replaces the default keyboard shortcuts of KiCad 10.0 with those of Altium Designer wherever a matching function exists. It changes 111 of 890 entries; all others keep the KiCad default.

- **76 functions** now use the shortcut from the Altium documentation.
- **35 functions** use a free key that does not come from Altium. In most cases, their old shortcut was needed for an Altium function.
- **≈** marks functions that only roughly match their Altium counterpart.

> **Status:** The assignments were checked for duplicates by script but have not yet been tested in KiCad itself. See "Please test".

## Installation

1. Back up your current shortcuts: copy your own `user.hotkeys` from the KiCad configuration folder (on Windows usually `%APPDATA%\kicad\10.0`).
2. In KiCad, open *Preferences → Hotkeys*, import the new `user.hotkeys` and confirm with *OK*.
3. To go back, import your backup or reset the shortcuts to their defaults in the same dialog.

Press `Ctrl+F1` in KiCad at any time to see the list of active shortcuts.

## The biggest changes

**If you are used to KiCad**, these are the most likely to trip you up:

- `R` no longer rotates. Use `Space` instead.
- `X` no longer starts routing in the PCB Editor; it mirrors. Start routing with `Ctrl+W`.
- `W` no longer draws a wire in the schematic. That is also `Ctrl+W`.
- `F` no longer flips components to the other side. Use `L`; locking is now `Shift+L`.
- `PgUp`/`PgDn` zoom instead of changing the layer or sheet.

**If you are used to Altium**, keep in mind:

- Menu sequences such as `P, T` or `T, G, A` are not available. KiCad stores only a single key combination per shortcut.
- `Ctrl+F` is Find in the PCB Editor. Use `Ctrl+Alt+F` to flip the board view.
- `Ctrl+Shift+V` is Paste Special. Use `Ctrl+Alt+V` to distribute vertically.
- `3` opens the 3D viewer in a separate window. `1` and `2` do not switch views; they change the spacing during length tuning.
- `Ctrl+H` is Find and Replace and does not select connected objects in the PCB Editor. Use `Tab` for that.

## All changed shortcuts

"–" means not assigned before. `Num Pad` refers to the numeric keypad. Each table lists the Altium shortcuts first, followed by the functions moved to a free key.

### General (all editors) (31)

| Function | Old (KiCad) | New |
|---|---|---|
| Previous marker (ERC/DRC) | – | `Ctrl+Shift+F4` |
| Move cursor down fast | `Ctrl+Down` | `Shift+Down` |
| Move cursor left fast | `Ctrl+Left` | `Shift+Left` |
| Move cursor right fast | `Ctrl+Right` | `Shift+Right` |
| Move cursor up fast | `Ctrl+Up` | `Shift+Up` |
| Edit grids | – | `Ctrl+G` |
| Next grid | `N` | `G` |
| Previous grid | `Shift+N` | `Shift+G` |
| Cycle single-layer/contrast mode ≈ | `H` | `Shift+S` |
| Toggle magnetic snapping ≈ | `Shift+S` | `Shift+E` |
| Reset local (delta) coordinates | `Space` | `Ins` |
| Open 3D viewer | `Alt+3` | `3` |
| Show/hide Properties panel | – | `F11` |
| Show/hide grid | – | `Ctrl+Shift+G` |
| Toggle units (mm/mil) | `Ctrl+U` | `Q` |
| Center view on cursor | `F4` | `Home` |
| Zoom to all objects | `Ctrl+Home` | `Ctrl+PgDn` |
| Zoom in | `F1` | `PgUp` |
| Zoom out | `F2` | `PgDn` |
| Redraw view | `F5` | `End` |
| Find and replace | `Ctrl+Alt+F` | `Ctrl+H` |
| Measure | `Ctrl+Shift+M` | `Ctrl+M` |
| Double-click via keyboard | `End` | `Shift+End` |
| Pan down | `Shift+Down` | `Ctrl+Down` |
| Pan left | `Shift+Left` | `Ctrl+Left` |
| Pan right | `Shift+Right` | `Ctrl+Right` |
| Pan up | `Shift+Up` | `Ctrl+Up` |
| Toggle grid overrides | `Ctrl+Shift+G` | `Alt+Shift+G` |
| Zoom to entire sheet/board | `Home` | `Alt+Home` |
| Finish current action | `End` | `Shift+End` |
| Search panel | `Ctrl+G` | `Ctrl+Alt+G` |

### Schematic Editor (17)

| Function | Old (KiCad) | New |
|---|---|---|
| Align bottom | – | `Ctrl+Shift+B` |
| Align left | – | `Ctrl+Shift+L` |
| Align right | – | `Ctrl+Shift+R` |
| Align top | – | `Ctrl+Shift+T` |
| Align to grid | – | `Ctrl+Shift+D` |
| Clear net highlighting | `~` | `Shift+C` |
| Draw wire | `W` | `Ctrl+W` |
| Rotate counterclockwise | `R` | `Space` |
| Rotate clockwise | `Shift+R` | `Shift+Space` |
| Run simulation | `R` | `F9` |
| Cycle line mode (angle) | `Shift+Space` | `Ctrl+Shift+Space` |
| Hierarchy navigator | `Ctrl+H` | `Ctrl+Alt+H` |
| Place no-connect | `Q` | `N` |
| Repeat last item | `Ins` | `Shift+Ins` |
| Drag with connections | `G` | `Shift+M` |
| Next schematic sheet | `PgDn` | `Alt+PgDn` |
| Previous schematic sheet | `PgUp` | `Alt+PgUp` |

### PCB Editor (46)

| Function | Old (KiCad) | New |
|---|---|---|
| Align bottom | – | `Ctrl+Shift+B` |
| Align left | – | `Ctrl+Shift+L` |
| Align right | – | `Ctrl+Shift+R` |
| Align top | – | `Ctrl+Shift+T` |
| Distribute horizontally with even gaps | – | `Ctrl+Shift+H` |
| Next layer | `+` | `Num Pad +` or `+` |
| Previous layer | `-` | `Num Pad -` or `-` |
| Toggle between layer pair ≈ | `V` | `Num Pad *` or `V` |
| Cycle net color mode ≈ | – | `F5` |
| Next footprint | – | `Alt+Right` |
| Previous footprint | – | `Alt+Left` |
| Clear net highlighting | `~` | `Shift+C` |
| Flip to other side of board | `F` | `L` |
| Mirror horizontally | – | `X` |
| Mirror vertically | – | `Y` |
| Rotate counterclockwise | `R` | `Space` |
| Rotate clockwise | `Shift+R` | `Shift+Space` |
| Finish routing selection automatically (Altium: ActiveRoute) ≈ | `Shift+F` | `Shift+A` |
| Custom track width/via size ≈ | `Q` | `Shift+W` |
| Cycle routing mode | – | `Shift+R` |
| Place via (while routing) | `V` | `Num Pad *` or `V` |
| Select layer and place via (while routing) | `<` | `Ctrl+L` |
| Route single track | `X` | `Ctrl+W` |
| Switch track posture (while routing) | `/` | `Space` |
| Cycle corner style (while routing) | `Ctrl+/` | `Shift+Space` |
| Expand selection to connection ≈ | `U` | `Tab` |
| Unroute selection ≈ | – | `Ctrl+Del` |
| Length tuning: decrease amplitude | `4` | `,` |
| Length tuning: increase amplitude | `3` | `.` |
| Distribute vertically with even gaps | – | `Ctrl+Alt+V` |
| Flip board view | – | `Ctrl+Alt+F` |
| Bottom layer | `PgDn` | `Alt+PgDn` |
| Top layer | `PgUp` | `Alt+PgUp` |
| Cycle line mode (angle) | `Shift+Space` | `Ctrl+Shift+Space` |
| Lock/unlock | `L` | `Shift+L` |
| Previous (smaller) track width | `Shift+W` | `Alt+Shift+W` |
| Draw Bézier curve | `Ctrl+Shift+B` | `Alt+Shift+B` |
| Draw line | `Ctrl+Shift+L` | `Alt+Shift+L` |
| Orthogonal dimension | `Ctrl+Shift+H` | `Alt+Shift+H` |
| Place text | `Ctrl+Shift+T` | `Alt+Shift+T` |
| Zone cutout | `Shift+C` | `Alt+Shift+C` |
| Move items one by one | `Ctrl+M` | `Ctrl+Shift+M` |
| Drag track at free angle | `G` | `Shift+D` |
| Route selection from other end | `Shift+E` | `Shift+F` |
| 45° corners (while routing) | `Ctrl+W` | `Ctrl+Alt+Shift+W` |
| Add corner | `Ins` | `Shift+Ins` |

### 3D Viewer (15)

| Function | Old (KiCad) | New |
|---|---|---|
| Copy 3D image to clipboard | – | `Ctrl+C` |
| Pan view down | `Down` | `Ctrl+Num Pad 2` or `Down` |
| Pan view left | `Left` | `Ctrl+Num Pad 4` or `Left` |
| Pan view right | `Right` | `Ctrl+Num Pad 6` or `Right` |
| Pan view up | `Up` | `Ctrl+Num Pad 8` or `Up` |
| Rotate clockwise around X | – | `Num Pad 2` |
| Rotate counterclockwise around X | – | `Num Pad 8` |
| Rotate clockwise around Y | – | `Num Pad 6` |
| Rotate counterclockwise around Y | – | `Num Pad 4` |
| View from back | `Shift+Y` | `Ctrl+Num Pad 7` or `Shift+Y` |
| View from bottom | `Shift+Z` | `Ctrl+Num Pad 1` or `Shift+Z` |
| View from front | `Y` | `Num Pad 7` or `Y` |
| View from left | `Shift+X` | `Num Pad 3` or `Shift+X` |
| View from right | `X` | `Ctrl+Num Pad 3` or `X` |
| View from top | `Z` | `0` or `Num Pad 1` |

### Gerber Viewer (2)

| Function | Old (KiCad) | New |
|---|---|---|
| Next layer | `PgDn` | `Alt+PgDn` |
| Previous layer | `PgUp` | `Alt+PgUp` |

## Notes

- **Same key, different situation:** Some keys are assigned twice on purpose. `Space` normally rotates, but switches the track posture while routing. KiCad gives priority to the active tool.
- **Keyboards without a numeric keypad:** Changing layers, placing vias, and the 3D views and panning each have a second shortcut. Only 3D rotation around X and Y requires the keypad.
- **Num Lock** should be on for the numeric keypad shortcuts.
- **`Ctrl+Alt` shortcuts:** On keyboard layouts with an `AltGr` key, Windows treats `AltGr` as `Ctrl+Alt`.
- **`Alt+Shift`** switches the input language on Windows if more than one is installed. You can turn this off in the Windows settings if it gets in the way.

## Please test

- **3D Viewer:** The rotation direction of `Num Pad 2/4/6/8` may be reversed. If so, swap the two shortcuts for the affected axis.
- **Project Manager:** `Ctrl+M` opens the Plugin and Content Manager there and may conflict with Measure. `Ctrl+G` (Gerber Viewer) was already assigned twice by default.
- **Linux/macOS:** `Ctrl+W` may be reserved for closing windows. If so, assign a different shortcut for drawing wires and routing tracks.

## Sources

- [Altium: Schematic Editor shortcuts](https://www.altium.com/documentation/altium-designer/shortcut-keys-schematic-editors)
- [Altium: PCB Editor shortcuts](https://www.altium.com/documentation/altium-designer/shortcut-keys/pcb-editors)
- [Altium: General shortcuts](https://www.altium.com/documentation/altium-designer/shortcut-keys)
