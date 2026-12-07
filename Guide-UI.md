
Back to [Home](Home) · Prev: [Animation Guide](Guide-Animation)

How to make a HUD or a menu with Meteor's game UI. Documents are written in RmlUi's HTML/CSS-like languages. How it works inside: [UI](UI). RmlUi's own language reference: [RML](https://mikke89.github.io/RmlUiDoc/pages/rml.html) and [RCSS](https://mikke89.github.io/RmlUiDoc/pages/rcss.html).

## 1. Create a widget

In the **Assets** window: right-click → **Create → UI Widget**, name it `Hud`. You get a folder:

```
UI_Hud/
├── Hud.muia          the widget: points at the parts below
└── res/
    ├── Hud.rml       structure (elements)
    ├── Hud.rcss      styles
    └── Hud.lua       behaviour (a WidgetBehaviour script)
```

Selecting `Hud.muia` shows its parts in the inspector. You can swap the structure, add more style sheets (applied in order), change the behaviour, or set **Tick when paused**, then click **Save**.

## 2. Write the structure

`Hud.rml` (the inspector has **Open in external editor**):

```html
<rml>
<head><title>Hud</title></head>
<body>
    <div class="panel">
        <p>Health: <span id="health">100</span></p>
        <button id="pause" onclick="onPauseClicked">Pause</button>
    </div>
</body>
</rml>
```

- Give elements you want to reach from Lua an `id`. Ids only need to be unique within this widget.
- `onclick="onPauseClicked"` calls the method `onPauseClicked` on this widget's behaviour. Any `on<event>` works: `onmouseover`, `onchange`, `onkeydown`, …

## 3. Style it

`Hud.rcss`. Keep every rule under `.w-Hud` (the class the widget's root gets) so it can't leak into other widgets:

```css
.w-Hud { font-family: "Meteor Sans"; font-size: 18dp; color: #ffffff; }
.w-Hud .panel { position: absolute; top: 16dp; left: 16dp; padding: 8dp; background-color: #00000099; }
.w-Hud #health.low { color: #ff5050; }
```

**"Meteor Sans"** is the engine's built-in font (Open Sans). To use your own, drop a `.ttf` or `.otf` into the project and use its family name; the font's inspector shows the name and lets you override it.

## 4. Write the behaviour

`Hud.lua`:

```lua
local Hud = CLASS("Hud", WidgetBehaviour) {
    _health = nil,

    onCreate = function(self)
        self._health = self.widget:findElement("health")
    end,

    setHealth = function(self, value)
        self._health:setText(tostring(value))
        self._health:setClass("low", value < 25)
    end,

    onPauseClicked = function(self, event)
        MApplication.getAppInstance():pause(true)
    end,
}

return Hud
```

Hooks you can define: `onCreate`, `onAddToViewport`, `onRemove`, `onWidgetTick(self, dt)`. Find elements in `onCreate`, not in field defaults: it runs again when you edit the `.rml` while playing.

## 5. Show it from gameplay

On an entity script (for example the player):

```lua
onStart = function(self)
    self._hud = MUIWidget.create("assets/UI_Hud/Hud.muia")
    self._hud:addToViewport(0)          -- layer 0; higher layers draw on top
end,

takeDamage = function(self, amount)
    self._hp = (self._hp or 100) - amount
    self._hud:getBehaviour():setHealth(self._hp)
end,
```

- `removeFromViewport()` hides it and keeps its state; `addToViewport(z)` shows it again. `destroy()` frees it.
- A widget handle that's gone (destroyed, or Play stopped) reports `isValid() == false` and its calls do nothing.
- `SViewport.getMainViewport():clear()` takes every widget off the screen.

Press **Play**. The HUD appears over the game in the Scene view.

## Scaling to the screen

Write sizes in `dp` (as above) and pick how they scale in **Edit → Project Settings → UI**: the **reference resolution** you designed at, and a **scale mode** — *Constant Pixel Size* (no scaling), *Match Width*, *Match Height*, *Shrink* (the layout always fits) or *Expand* (fills the screen, may overflow). The page shows what `1dp` becomes at common screen sizes, and changes apply to the running game immediately. `px` values never scale. Details: [UI](UI#scaling-and-reference-resolution).

## Mouse, cursor and UI clicks

- The UI gets input first. Use `SInput.isUIConsumingMouse()` so clicking a button doesn't also fire your weapon, and `SInput.isUIConsumingKeyboard()` while a text field has focus.
- Mouse-look: `SCursor.setCursorState(ECursorState.Locked)`. In the editor, press **Escape** to get the cursor back. For a menu, set it back to `ECursorState.Free`. See [Input](Input).

## Pause menus

When the game is paused, physics and entity ticks stop but the UI keeps running: buttons, hover and RmlUi animations work. `onWidgetTick` runs while paused only if **Tick when paused** is on (the `.muia` setting, or `self.widget:setTickWhenPaused(true)`).

## Nesting widgets

Build bigger screens from smaller widgets:

```html
<widget src="guid:..." id="healthBar"/>
```

Copy a `.muia`'s GUID from its inspector. The nested widget has its own behaviour; the parent reaches it with `self.widget:findWidget("healthBar"):getBehaviour()`. If you used paths, the structure's inspector has **Convert paths to GUIDs**.

## Tips

- Edit `.rml`, `.rcss`, textures and fonts while playing: live widgets rebuild in place.
- Turn on **UI Debugger** in the Scene view toolbar during Play to inspect elements, styles and events ([Debugging Tools](Debugging-Tools#ui-debugger)).
- Text set with `setText` is shown as typed (markup is escaped). Use `setInnerRml` for markup.
