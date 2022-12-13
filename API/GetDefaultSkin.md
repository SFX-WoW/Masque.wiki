<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `GetDefaultSkin` method of [Masque's API] returns the name and table of the current default skin.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Get the default skin.
local SkinID, SkinData = Masque:GetDefaultSkin()
```

## [Reference][Top]

### Signature

```lua
"SkinID", {SkinData} = {Masque}:GetDefaultSkin()
```

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `SkinID` | _string_ | The name of the default skin. |
| `SkinData` | _table_ | The table for the default skin. |

## [History][Top]

**10.0.2** `100002`

- Added the `SkinData` return.

**8.2.5** `80200`

- Method added.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
