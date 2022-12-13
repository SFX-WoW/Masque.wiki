<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `GetGloss` method of [Masque's API] returns the `Gloss` texture currently assigned to a button.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Get the Gloss texture.
local Gloss = Masque:GetGloss(Button)
```

## [Reference][Top]

### Signature

```lua
{Gloss} = {Masque}:GetGloss({Button})
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | The button object to retrieve the `Gloss` texture from. |

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `Gloss` | _table_ | The `Gloss` texture object assigned to `Button`. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
