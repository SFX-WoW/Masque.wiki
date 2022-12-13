<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `GetShadow` method of [Masque's API] returns the `Shadow` texture currently assigned to a button.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Get the Shadow texture.
local Shadow = Masque:GetShadow(Button)
```

## [Reference][Top]

### Signature

```lua
{Shadow} = {Masque}:GetShadow({Button})
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | The button object to retrieve the `Shadow` texture from. |

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `Shadow` | _table_ | The `Shadow` texture object assigned to `Button`. |

## [History][Top]

**8.2.5** `80200`

- Method added.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
