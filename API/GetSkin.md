<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `GetSkin` method of [Masque's API] returns skin data for the specified skin.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Get the "Blizzard Modern" skin.
local Skin = Masque:GetSkin("Blizzard Modern")
```

## [Reference][Top]

### Signature

```lua
{SkinData} = {Masque}:GetSkin("SkinID")
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `SkinID` | _string_ | Yes | The name of the skin to retrieve. |

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `SkinData` | _table_ | A table containing the skin's region settings. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
