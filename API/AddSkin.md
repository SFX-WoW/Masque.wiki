<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `AddSkin` method of [Masque's API] adds a skin and its associated information to Masque.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Add a new skin to Masque.
Masque:AddSkin("New Skin", {
   -- Skin settings here.
})
```

## [Reference][Top]

### Signature

```lua
{Masque}:AddSkin("SkinID", {SkinData})
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `SkinID` | _string_ | Yes | The name of the skin. |
| `SkinData` | _table_ | Yes | A table containing the skin settings for regions. |

<details open>
<summary><strong>Notes</strong></summary><p>

- Any regions omitted from the `SkinData` table will fall back to the settings of the default skin.
- Information on skin settings can be found in the [region section](Regions "Region Reference").

</p></details>

## [History][Top]

**9.0.4** `90002`

- Removed the `Replace` parameter.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
