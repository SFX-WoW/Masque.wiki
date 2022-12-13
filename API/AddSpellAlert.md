<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `AddSpellAlert` method of [Masque's API] adds a spell alert texture set for a custom shape.

#### Example

```Lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

local glow = "Path\\To\\Glow\\Texture"
local ants = "Path\\To\\Ants\\Texture"

-- Add custom spell alert textures.
Masque:AddSpellAlert("Shape", glow, ants)
```

<details open>
<summary><strong>Notes</strong></summary><p>

- Any skin that will use this texture set must have a matching `Shape` parameter.

</p></details>

## [Reference][Top]

### Signature

```lua
{Masque}:AddSpellAlert("Shape", "Glow", "Ants")
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Shape` | _string_ | Yes | The name of the custom shape to assign the texture set to. |
| `Glow` | _string_ | Yes | The path to the `Glow` texture. |
| `Ants` | _string_ | Yes | The path to the `Ants` texture. |

<details open>
<summary><strong>Notes</strong></summary><p>

- Missing `Glow` and `Ants` textures will fall back to the default `Square` set if missing.
- The `Glow` and `Ants` parameters will overwrite those of an existing shape of the same name, if provided.

</p></details>

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
