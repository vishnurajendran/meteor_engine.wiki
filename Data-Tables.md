
Back to [Home](Home) · Prev: [Asset System](Asset-System) · Next: [Rendering](Rendering)

Code: `src/core/engine/data/data_assets/` (asset), `src/editor/editorwindows/tableeditor/` (Table Editor), `src/editor/editorassetmanager/data_asset_creators.cpp` (Create menu)

Data tables are `.csv` files that gameplay code and scripts read as tables: item stats, dialogue lines, level lists, tuning values. They are ordinary assets (GUID, `.meta`, hot reload, packing) edited in the editor's **Table Editor**.

## The format

```text
Name,   Damage, Weight
Sword,  12,     3.5
Bow,    8,      1.2
```

- The **first line** is the header: the column names.
- Every later line is a **row**. Rows and columns are 0-based.
- The **first column is the row's key**, for lookups by name (`getValueByKey`).
- Fields follow **RFC 4180**: a field in double quotes may hold commas, line breaks and doubled quotes (`"Smith, John"`, `"6"" tall"`). Blank lines are skipped; CRLF and LF and a UTF-8 BOM are accepted.
- **Values are strings**, not trimmed. Convert them where they are used (`tonumber` in Lua).

## `MDataAsset` and `MTableDataAsset`

`MDataAsset` is the base of all data assets: assets that hold data for gameplay code and scripts, loaded straight from their source file. `MTableDataAsset` is the first one; its importer `MTableDataAssetImporter` takes `.csv`.

| Group | Functions (all script-bound) |
|---|---|
| Shape | `getRowCount()`, `getColumnCount()`, `getAllColumnNames()`, `hasColumn(name)`, `getColumnIndex(name)` (−1 if none) |
| By index | `getValueAt(row, column)`, `getValue(row, columnName)`, `getRow(row)`, `getAllValuesInColumn(name)` |
| By key | `hasRow(key)`, `findRow(key)` (−1 if none), `getValueByKey(key, columnName)` |

Out-of-range reads return an empty string and log a warning.

Editing functions — `setValueAt`, `insertRow/removeRow/moveRow`, `insertColumn/removeColumn/renameColumn/moveColumn`, `setTable` — change the table in memory and mark the asset dirty; `save()` writes it back as CSV (CRLF, quoting fields that need it). They are for the editor and **not bound to scripts**: at runtime a table is read-only.

## From Lua

```lua
local handle = MAssetManager.find("assets/resources/data/items.csv")
if handle:isValid() then
    local items = MTableDataAsset(handle:get())
    local damage = tonumber(items:getValueByKey("Sword", "Damage"))   -- 12
    for row = 0, items:getRowCount() - 1 do
        print(items:getValueAt(row, 0), items:getValue(row, "Weight"))
    end
end
```

A table found by path at runtime must be in an always-pack folder (or named in full by a packed file) to be in a published build — see [Player and Publishing](Player-and-Publishing#what-gets-packed). A table referenced through a field (a `TAssetRef` on an entity) is packed with the scene that uses it.

## The Table Editor

**Window → Table Editor**, or double-click a `.csv` in the asset browser. **Create → Data → Data Table** makes a new table with a key column and one value column.

- Cells edit in place. Edits go straight to the asset (marked dirty, so play mode sees them); **Save** writes the file, **Revert** reloads it.
- Right-click a **column header** to rename, insert, move or delete the column; right-click a **row number** for the same on rows, plus Duplicate.
- The key column stays in view when scrolling horizontally. Empty or repeated keys and column names are flagged.
- **Undo / Redo** are the window's own buttons. The editor's Ctrl+Z / Ctrl+Y undo scene edits ([Editor](Editor-Meteorite#undo-and-redo)), not table edits.

## Strengths and weaknesses

**Strengths**
- Plain CSV: diffs well, opens in any spreadsheet program, no custom format to learn.
- Key lookups by the first column cover the common "stats by name" case without code.
- Same asset pipeline as everything else: GUIDs, hot reload, packing, the reference map.

**Weaknesses**
- Values are untyped strings; every reader converts.
- One table per file; no references between tables or typed columns yet.
- Read-only at runtime.
