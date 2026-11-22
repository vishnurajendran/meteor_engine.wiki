
Back to [Home](Home) · Prev: [Compositions (Prefabs)](Compositions-Prefabs) · Next: [Settings and Project Files](Settings-and-Project-Files)

Code: `src/core/engine/input/` — `SInput`, `EKeyCode`, `EMouseButton`, `SCursor`, `ECursorState`, `IInputSubsystem`, `MSfmlInputSubsystem`

Keyboard and mouse. The mouse, the cursor API and the UI-consumption queries arrived with the game UI (PR #28, November 2026).

## Keyboard

`SInput` snapshots every key once per frame from SFML and keeps the previous frame for edge detection.

| Call | True when |
|---|---|
| `SInput.isDown(key)` | The key is held |
| `SInput.pressedThisFrame(key)` | Went down this frame |
| `SInput.pressedAndReleased(key)` | Went up this frame |
| `isCtrlDown / isShiftDown / isAltDown` | Either side held |
| `getKeyName(key)` | Display name |

`EKeyCode` matches `sf::Keyboard::Key` one to one (a zero-cost cast).

## Mouse

All positions are in **game viewport pixels from the top-left corner**: the window in the player, the Scene view's game image in the editor during Play. Values are latched once per frame, like keys.

| Call | Returns |
|---|---|
| `SInput.getMousePos()` | `SVector2` pointer position. Keeps its last value while the pointer is outside the viewport |
| `SInput.getMouseDelta()` | `SVector2` movement since last frame (+x right, +y down). Zero on the frame the pointer re-enters |
| `SInput.getMouseButton(b)` | The button is held. A click shorter than a frame still reads as held for one frame |
| `SInput.mouseButtonPressedThisFrame(b)` | Went down this frame |
| `SInput.mouseButtonPressedAndReleased(b)` | Went up this frame (a completed click) |
| `SInput.getMouseScrollDelta()` | Vertical wheel this frame, −1..1, positive = up. Several notches clamp to ±1; touchpads give fractions |

Buttons are `EMouseButton.Left` (0), `Middle` (1), `Right` (2). Side buttons are read by number: `SInput.getMouseButton(3)` in Lua, `static_cast<EMouseButton>(3)` in C++. Unknown ids read as up.

## Cursor

`SCursor` controls the cursor over the game viewport. Visibility and locking are separate:

| `ECursorState` | Behaviour |
|---|---|
| `Free` | Moves freely and can leave the window |
| `Confined` | Kept inside the window. In the editor this behaves as `Free` (the Scene view can't confine the OS cursor) |
| `Locked` | Hidden whatever `setCursorVisible` says, and held at the viewport's centre. `getMouseDelta()` keeps reporting raw mouse motion; `getMousePos()` reads the centre. Use it for mouse-look |

```lua
SCursor.setCursorState(ECursorState.Locked)   -- mouse-look
SCursor.setCursorVisible(false)               -- hidden but free to move
```

Both reset to visible / `Free` when Play stops. In the editor, **Escape** unlocks and shows the cursor (the state becomes `Free`, visible, and scripts see that too).

## UI consumption

The game UI ([UI](UI)) gets input **before** gameplay. Key and mouse queries keep working either way; check these to ignore input the UI took:

| Call | True while |
|---|---|
| `SInput.isUIConsumingMouse()` | The pointer is over a UI element (not a widget's transparent background) or dragging one |
| `SInput.isUIConsumingKeyboard()` | A text field in the game UI has keyboard focus |

The same queries are on `SViewport`.

```lua
onTick = function(self, dt)
    if SInput.isUIConsumingMouse() then return end   -- clicked a button, don't shoot
    if SInput.mouseButtonPressedThisFrame(EMouseButton.Left) then self:fire() end
end,
```

## How it works

```mermaid
flowchart LR
    OS(["OS keyboard"]):::ext
    WIN(["Window events<br/>mouse move, buttons, wheel"]):::ext
    HOST{{"<b>Viewport host</b><br/>player window or Scene view<br/>maps to viewport pixels"}}:::core
    UI["<b>Game UI</b><br/>MViewport<br/>consumes first"]:::sub
    IN[("<b>IInputSubsystem</b><br/>MSfmlInputSubsystem<br/>poll() latches once per frame")]:::data
    S(["<b>SInput / SCursor</b><br/>scripts, gameplay"]):::app

    WIN --> HOST
    HOST --> UI
    HOST -->|onMouseMoved / Button / Scrolled| IN
    OS -->|poll| IN
    IN --> S
    UI -. isUIConsuming .-> S

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
```

- State lives in the **input subsystem** (`IInputSubsystem`, SFML implementation `MSfmlInputSubsystem` in `input/impl_sfml/`). `SInput` and `SCursor` are static facades over it, so scripts and shortcuts don't care where the state lives. With no input subsystem registered, everything reads as up.
- **Keys** are read from the OS in `poll()`.
- **The mouse** is fed from window events by whatever owns the window (`onMouseMoved`, `onMouseLeft`, `onMouseButton`, `onMouseScrolled`, `onMouseRawMoved`), already mapped to the game viewport, and latched by `poll()`.
- **Cursor lock:** each frame the viewport host calls `setMouseLocked(locked, centre)`. While locked, the position reads the centre, cursor moves are ignored (the host keeps warping the OS cursor back) and the delta comes from raw motion.

| Program | Where | Notes |
|---|---|---|
| Editor | `MImGuiWindow::drawGUI` → `input->poll()` | Then editor shortcuts are dispatched (skipped while typing in a text field or publishing). During Play, `MEditorSceneViewWindow` forwards mouse events over the game image (and the releases and drags of presses that started there) to the UI and the input subsystem |
| Player | `MPlayerApplication::run`: window events (UI first), then the viewport host's cursor update, then `input->poll()` — before physics and the scene update | When the window has no focus, `input->releaseAll()` makes everything read as released |

> **Why the focus check**
>
> SFML reads keys system-wide. Without the check, typing in another window would move the player. A key held when focus is lost reports a release.

## Missing
- Gamepads
- Action/axis mapping and rebinding (would belong in `MPlayerSettings`)
- Horizontal scroll

## Strengths and weaknesses
**Strengths:** simple to use; edge detection for keys and buttons; UI gets first refusal; cursor lock works the same in the editor and the player; safe in unfocused windows.
**Weaknesses:** keys are polled (no events), so a key press shorter than a frame can be missed (mouse buttons are latched and aren't); no input abstraction layer.
