
Back to [Home](Home) · Prev: [Compositions (Prefabs)](Compositions-Prefabs) · Next: [Settings and Project Files](Settings-and-Project-Files)

Code: `src/core/engine/input/` — `SInput`, `EKeyCode`

## What exists

**Keyboard only.** `SInput` snapshots every key once per frame from SFML (`sf::Keyboard::isKeyPressed`) and keeps the previous frame for edge detection.

| Call | True when |
|---|---|
| `SInput.isDown(key)` | The key is held |
| `SInput.pressedThisFrame(key)` | Went down this frame |
| `SInput.pressedAndReleased(key)` | Went up this frame |
| `isCtrlDown / isShiftDown / isAltDown` | Either side held |
| `getKeyName(key)` | Display name |

`EKeyCode` matches `sf::Keyboard::Key` one to one (a zero-cost cast).

## Who polls it

Key state lives in the **input subsystem** (`IInputSubsystem`, SFML implementation `MSfmlInputSubsystem` in `input/impl_sfml/`). `SInput` is a static facade over it: its queries forward to the subsystem, so scripts and shortcuts don't care where the state lives. With no input subsystem registered every key reads as up.

| Program | Where | Notes |
|---|---|---|
| Editor | `MImGuiWindow::drawGUI` → `input->poll()` | Then editor shortcuts are dispatched (skipped while typing in a text field or publishing) |
| Player | Start of `MPlayerApplication::run`, before physics and scene updates | When the window has no focus, `input->releaseAll()` makes every key read as released |

> **📝 Why the focus check**
>
> SFML reads keys system-wide. Without the check, typing in another window would move the player. A key held when focus is lost reports a release.

In the editor, keys reach scripts during Play only while the editor's input polling runs. The editor polls every frame regardless of which panel is focused.

## Missing
- Mouse position, buttons, wheel, delta, cursor lock
- Gamepads
- Action/axis mapping and rebinding (would belong in `MPlayerSettings`)
- Text input for game UI

## Strengths and weaknesses
**Strengths:** trivial to use; edge detection; safe in unfocused windows.
**Weaknesses:** keyboard only; polling (no events), so very short presses between frames can be missed; no input abstraction layer.
