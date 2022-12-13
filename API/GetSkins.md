<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `GetSkins` method of [Masque's API] returns a table of skin data for all registered skins.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

local Skins = Masque:GetSkins()
```

## [Reference][Top]

### Signature

```lua
{SkinData} = {Masque}:GetSkins()
```

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `SkinData` | _table_ | A table containing all skin data. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
