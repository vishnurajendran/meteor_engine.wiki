
Back to [Home](Home) · Prev: [Animation](Animation) · User guide: [UI Guide](Guide-UI)

Screen-space game UI, built on **[RmlUi](https://github.com/mikke89/RmlUi) 6.1** (HTML/CSS-like documents). Merged in PR #28 (22 November 2026). It brought widget assets, fonts, a Lua `WidgetBehaviour`, a UI render stage, mouse input and the cursor API ([Input](Input)) with it.

Code: `src/core/engine/ui/` (viewport, widgets, assets, RmlUi interfaces, render stage), `src/core/engine/font/` (font assets), `src/editor/editorassetmanager/ui_asset_creators.*` and `editorwindows/inspector/asset_inspector_ui.cpp` (editor).

## Concepts

| Thing | What it is |
|---|---|
| **Structure** (`.rml`, `MUIStructureAsset`) | An RmlUi document: elements, ids, `on<event>` attributes, nested `<widget>` tags |
| **Style** (`.rcss`, `MUIStyleAsset`) | An RmlUi style sheet |
| **Widget** (`.muia`, `MUIWidgetAsset`) | The bundle: one structure, one or more styles (applied in order), an optional behaviour script, and `tickWhenPaused` |
| **Behaviour** | A Lua class extending `WidgetBehaviour`; each live widget gets its own instance |
| **Live widget** (`MUIWidget`) | A handle to a widget created from a `.muia` at runtime |
| **Element** (`MUIElement`) | A handle to one element of a widget, found by id |
| **Viewport** (`MViewport`) | A screen surface widgets are added to, with z-ordered layers. v1 has one: the player window, or the editor's Scene view during Play |
| **Font** (`.ttf` / `.otf`, `MFontAsset`) | Any font asset is usable in `.rcss` by its family name |

```mermaid
flowchart LR
    subgraph assets["Assets"]
        direction TB
        MUIA[("<b>.muia</b><br/>widget")]:::data
        RML[/".rml structure"/]:::data
        RCSS[/".rcss styles"/]:::data
        LUA[/".lua WidgetBehaviour"/]:::data
        FNT[/".ttf / .otf fonts"/]:::data
        MUIA --> RML & RCSS & LUA
    end

    subgraph runtime["MViewportSubsystem"]
        direction TB
        CRE["<b>MUIWidget.create</b><br/>build document, nest widgets,<br/>combine styles, onCreate"]:::core
        VP{{"<b>MViewport</b><br/>Rml::Context, z-ordered layers"}}:::app
        BEH["<b>behaviour instance</b><br/>{ widget = handle }"]:::sub
        CRE --> VP
        CRE --> BEH
    end

    ST(["<b>MUIRenderStage</b><br/>composite + 600"]):::hot
    IN(["Window / Scene view<br/>input, UI first"]):::ext

    MUIA --> CRE
    FNT -. registered with RmlUi .-> VP
    VP --> ST
    IN --> VP
    VP -. on&lt;event&gt; .-> BEH

    classDef app fill:#1f3a5f,stroke:#4a90d9,stroke-width:2px,color:#ffffff
    classDef core fill:#e8f1fb,stroke:#4a90d9,stroke-width:1.5px,color:#1b2a3a
    classDef sub fill:#e9f6ec,stroke:#3fa75a,stroke-width:1.5px,color:#163a20
    classDef data fill:#fff4e2,stroke:#e0952a,stroke-width:1.5px,color:#4a3000
    classDef ext fill:#f3eafd,stroke:#9467d6,stroke-width:1.5px,color:#2e1a47
    classDef hot fill:#fff8c5,stroke:#bf8700,stroke-width:2px,color:#3b2e00
    style assets fill:transparent,stroke:#e0952a,stroke-dasharray:4 3
    style runtime fill:transparent,stroke:#4a90d9,stroke-width:1.5px
```

## The .muia file

References are GUIDs, like scenes, so moving or renaming the parts keeps the widget intact (paths are accepted when reading and rewritten as GUIDs on save):

```xml
<widget version="1" tickWhenPaused="true">
    <structure>guid:...</structure>
    <style>guid:...</style>          <!-- one or more, applied in order -->
    <behaviour>guid:...</behaviour>  <!-- optional -->
</widget>
```

`MUIWidgetAsset` is a deferred-load asset that depends on its parts, so editing any part reloads the widget.

## Widgets at runtime

### Creating and showing

```lua
self.hud = MUIWidget.create("assets/UI_Hud/Hud.muia")   -- path, "guid:...", or an MAssetHandle
self.hud:addToViewport(0)                                 -- layer; higher draws on top
self.hud:getBehaviour():setHealth(100)                    -- call into its behaviour
```

`create` builds the widget in the main viewport but doesn't show it; its behaviour's `onCreate` has run when it returns. On failure it returns an invalid handle and logs why.

| `MUIWidget` call | Does |
|---|---|
| `addToViewport(z)` | Show at layer `z`, or move it there. Also re-adds a removed widget |
| `removeFromViewport()` | Take it off the screen; it and its behaviour's state are kept |
| `destroy()` | Remove and free it and its nested widgets; every handle becomes invalid |
| `setVisible(b)` / `isVisible()` | Hide or show without removing |
| `isValid()`, `isInViewport()`, `getZOrder()`, `getName()` | Queries |
| `findElement(id)` | An `MUIElement` among this widget's **own** elements (not nested widgets'), so ids only need to be unique within one widget |
| `findWidget(id)` / `getParent()` | Nested widget by its `<widget id>`, or the widget this one is nested in |
| `setTickWhenPaused(b)` | Override the `.muia` default per instance |
| `getBehaviour()` | The behaviour's Lua table, or nil (hand-bound in `ui_bindings.h`) |

A handle is `{ viewport id, widget id, generation }` and resolves on every call, so a widget destroyed elsewhere, or cleared when Play stops, gives `isValid() == false` and calls become no-ops instead of crashing — the same contract as asset handles.

The viewport itself: `SViewport.getMainViewport()` returns an `MViewport` with `addWidget(w, z)`, `removeWidget(w)`, `getCurrentWidget(z)` (the last widget added on that layer), `clear()`, `getWidth()/getHeight()`. Within a layer, the widget added later draws on top.

### Elements

```lua
local label = self.widget:findElement("health")
label:setText("100")                  -- plain text, markup escaped
label:setClass("low", hp < 20)
label:setProperty("width", "50%")     -- any RCSS property; false if RmlUi rejects it
```

Also `getText`, `setInnerRml` (markup; any `<widget>` in it becomes a nested widget), `hasClass`, `removeProperty`, `setAttribute/getAttribute`, `getValue/setValue` (form controls), `setVisible/isVisible` (`display: none`), `focus`, `getWidget`, `getId`, `isValid`. An element handle is `{ widget, element id }` and is found again by id after a hot reload.

### Behaviours

```lua
local Hud = CLASS("Hud", WidgetBehaviour) {
    _healthLabel = nil,

    onCreate = function(self)                  -- elements exist; not yet on screen
        self._healthLabel = self.widget:findElement("health")
    end,

    setHealth = function(self, value)          -- called by gameplay via getBehaviour()
        self._healthLabel:setText(tostring(value))
    end,

    onPauseClicked = function(self, event)     -- onclick="onPauseClicked" in the .rml
        MApplication.getAppInstance():pause(true)
    end,
}
return Hud
```

| Hook | When |
|---|---|
| `onCreate(self)` | The widget's elements exist; nested widgets' behaviours already ran theirs. Runs **again** after a hot reload of the `.rml` — find elements here, not in field defaults |
| `onAddToViewport(self)` | Each time it is added to the viewport |
| `onRemove(self)` | It left the viewport: removed, destroyed, or Play stopped |
| `onWidgetTick(self, dt)` | Every frame while in the viewport, after every entity's `onLateTick`. While paused only if `tickWhenPaused`. `dt` is real time |

Each live widget gets its own instance `{ widget = <MUIWidget> }` with the class as metatable, the same way entity scripts get their entity. A `WidgetBehaviour` can't run on an entity and an entity `Behaviour` can't drive a widget; both are refused with an error.

### Events

Any `on<event>` attribute in a widget's `.rml` (`onclick`, `onmouseover`, `onchange`, `onkeydown`, …) names a method on that widget's behaviour, called with an `SUIEvent`:

| Field | |
|---|---|
| `type` | `"click"`, `"change"`, … |
| `targetId` | Element the event happened on (may be a child) |
| `currentId` | Element whose attribute is being handled |
| `mouseX`, `mouseY` | Viewport pixels, mouse events |
| `key` | `EKeyCode`, key events |
| `value` | New value, `change` / `submit` events |
| `stopPropagation()` | Only works while the handler runs |

On a nested `<widget>` tag, the attribute goes to the **enclosing** widget's behaviour, since it is written in that widget's file. An unknown method is logged once per widget.

## Nesting widgets

```html
<widget src="guid:..." id="health"/>
```

inside a widget's `.rml` embeds another `.muia`. The nested widget's element is filled from its `.rml` `<body>` (its `<head>` is not used — its styles come from its `.muia`), it gets its own behaviour, and the parent finds it with `findWidget("health")`. Cycles are detected through the chain of `.muia` GUIDs. A nested widget is destroyed with its parent.

Use `guid:` references so moves and renames keep working; the structure inspector's **Convert paths to GUIDs** rewrites path references.

## Styles and fonts

- A top-level widget's stylesheet is combined from: the engine's base rules, the document's own `<link>`/`<style>`, then every widget's `.rcss` (its own and its nested widgets'). The sheet is applied before RmlUi lays the document out, so text never formats unstyled.
- CSS isn't scoped per widget, so every live widget's root gets the class **`w-<Name>`** (the `.muia` file name). Generated styles put every rule under it, and yours should too.
- **Fonts:** every font asset in the project is registered with RmlUi by its family name. The engine's Open Sans (`meteor_assets/engine_assets/fonts/open-sans/`) is registered as **"Meteor Sans"**, the default and fallback face. Font import settings (`.meta` → `<fontImport>`): `familyOverride` (empty = the file's own family) and `fallback` (use for glyphs other fonts lack). A changed family applies to running UI from the next Play.
- **Textures** used by UI get `ETextureType::UI`: alpha is premultiplied at import and the texture stays as sRGB-encoded RGBA8, matching how RmlUi blends onto the final image.

## Scaling and reference resolution

`MViewport::computeDpRatio`, engine settings `uiScaleMode`, `uiReferenceWidth`, `uiReferenceHeight` — edited in **Project Settings → UI**.

UI is designed at a **reference resolution** (default 1920×1080). Values written in `dp` are multiplied by RmlUi's density-independent pixel ratio; values in `px` never scale. The ratio comes from the viewport's pixel size and the scale mode:

| `EUIScaleMode` | `1dp` = |
|---|---|
| `ConstantPixelSize` (0, default) | 1 pixel at every resolution |
| `MatchWidth` (1) | screen width / reference width |
| `MatchHeight` (2) | screen height / reference height |
| `Shrink` (3) | the smaller of the two — the whole reference layout always fits |
| `Expand` (4) | the larger of the two — the layout fills the screen and may overflow |

`MViewport::setSize` re-applies the ratio every frame, so edits on the settings page show in the running game straight away. The page previews `1dp` at common screen sizes. In the player the viewport is the game's fixed **render resolution**, not the window ([Player and Publishing](Player-and-Publishing#render-resolution)), so the UI scales with the picture when the window is resized.

## The frame

`MViewportSubsystem` is registered by both applications. Like animation, it doesn't tick itself:

```
window events (UI first) → pending scene load → cursor lock + input poll → physics
  → onTick → animation → onLateTick
  → MViewportSubsystem::update(dt): onWidgetTick, then Rml::Context::Update
  → render: scene stages → post → composite → gizmos (editor) → MUIRenderStage
```

- **Input reaches the UI before gameplay**, so `SInput.isUIConsumingMouse/Keyboard()` are current when scripts read them ([Input](Input#ui-consumption)).
- **Paused:** physics and entity ticks stop, animation keeps evaluating, and the UI keeps running (input, events, RmlUi animations; `onWidgetTick` only with `tickWhenPaused`), so a pause menu works.
- **`MUIRenderStage`** draws the main viewport at `RS_Composite + 600` (after the editor's gizmos at +500), onto the final sRGB image, so a HUD is never bloomed or covered by gizmos. It is only added to pipelines that show a viewport — the player window and the editor's scene pipeline; thumbnails never draw UI. `RS_UserInterface` (7000) is reserved for future world-space UI drawn into the HDR scene.
- RmlUi starts on first use, once a GL context exists. If it can't (e.g. its GL3 renderer fails to compile), that is logged once and UI calls do nothing.

## Lifetime and play mode

- Each widget remembers the script **domain** that created it. When a domain is about to be destroyed (Stop in the editor, shutdown), `MEngineDomainSubsystem::onDomainRemoving` fires while its script context still exists, so the UI runs `onRemove` and frees those widgets first.
- When Play stops the cursor resets to visible / `Free`.
- Lua may destroy widgets from inside a hook or an event handler; those are finished once the outermost call returns (handles are already invalid).

## Hot reload

Live widgets rebuild in place when their `.rml`, `.rcss`, `.muia`, textures or fonts change, including while playing. `onCreate` runs again after the rebuild; `MUIElement` handles find their element again by id.

## Editor support

- **Create → UI Widget** makes a folder with everything a widget needs: `UI_<Name>/<Name>.muia` and `UI_<Name>/res/<Name>.rml` (sample panel, title, message and a button with `onclick`), `<Name>.rcss` (rules scoped under `.w-<Name>`) and `<Name>.lua` (a `WidgetBehaviour` with every hook stubbed). If a part fails, no `.muia` is written and the error names the part. Also **Create → UI → Structure (.rml)** and **UI → Style Sheet (.rcss)**.
- **Asset inspector:** `.muia` (structure, styles, behaviour, tick when paused, **Save**; edits apply to live widgets while playing), `.rml` (nested widgets, missing references, **Convert paths to GUIDs**, open in external editor), `.rcss`, and fonts (family, weight, italic, preview, **Family override** and **Fallback** with **Save & Reimport**).
- **Scene view during Play** is the game UI's viewport host: mouse events over the game image (and the releases and drags of presses that started there) and keys while the window is focused go to the UI and to `SInput`. It applies the cursor state; **Escape** unlocks a locked cursor.
- **UI Debugger** toggle in the Scene view toolbar (Play only): RmlUi's debugger over the game UI — element inspector, event log, outlines. See [Debugging Tools](Debugging-Tools#ui-debugger).
- New asset icons for fonts, `.rml`, `.rcss` and `.muia`.

## Build

RmlUi 6.1 is fetched by CMake as a release zip and built **static**, with the FreeType font engine and no samples, Lua bindings (scripting goes through Meteor's own), SVG or Lottie plugins. FreeType is SFML's copy: `cmake/FindFreetype.cmake` makes RmlUi's `find_package(Freetype)` use SFML's target so only one FreeType is linked. RmlUi's OpenGL 3 renderer (`Backends/RmlUi_Renderer_GL3.cpp`) is compiled as an engine source. See [Build System](Build-System).

## Strengths and weaknesses

**Strengths**
- Familiar HTML/CSS-style authoring with hot reload, including during Play.
- Safe handles (widgets, elements) that turn invalid instead of crashing.
- Widgets compose: nested widgets with their own behaviours and GUID references.
- Input ordering (UI first) and consumption queries are built in; pause menus work.

**Weaknesses / not yet**
- One viewport (no split screen, no render-to-texture or world-space UI yet).
- Styles are global per document; scoping relies on the `w-<Name>` convention.
- RmlUi's own data bindings and Lua plugin aren't used; UI state is pushed from scripts.
