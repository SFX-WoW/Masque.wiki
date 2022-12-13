<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `GetSlotIcon` method of [Masque's API] returns the `SlotIcon` texture currently assigned to a button.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Get the SlotIcon texture.
local SlotIcon = Masque:GetSlotIcon(Button)
```

## [Reference][Top]

### Signature

```lua
{SlotIcon} = {Masque}:GetSlotIcon({Button})
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | The button object to retrieve the `SlotIcon` texture from. |

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `SlotIcon` | _table_ | The `SlotIcon` texture object assigned to `Button`. |

## [History][Top]

**10.0.0** `100000`

- Method added.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
