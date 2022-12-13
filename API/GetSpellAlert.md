<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `GetSpellAlert` method of [Masque's API] returns the texture paths associated with the given shape.

#### Example

```Lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Get the texture paths.
local glow, ants = Masque:GetSpellAlert("Shape")
```

## [Reference][Top]

### Signature

```lua
"Glow", "Ants" = {Masque}:GetSpellAlert("Shape")
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Shape` | _string_ | Yes | The name of the shape to retrieve the textures for. |

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `Glow` | _string_ | The path to the `Glow` texture. |
| `Ants` | _string_ | The path to the `Ants` texture. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
