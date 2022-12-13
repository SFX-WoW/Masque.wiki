<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `GetBackdrop` method of [Masque's API] returns the `Backdrop` texture currently assigned to a button.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Get the Backdrop texture.
local Backdrop = Masque:GetBackdrop(Button)
```

## [Reference][Top]

### Signature

```lua
{Backdrop} = {Masque}:GetBackdrop({Button})
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | The button object to retrieve the `Backdrop` texture from. |

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `Backdrop` | _table_ | The `Backdrop` texture object assigned to `Button`. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
