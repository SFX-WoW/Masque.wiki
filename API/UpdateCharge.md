<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `UpdateCharge` method of [Masque's API] tells Masque to reapply skin settings to a charge cooldown.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Update the charge cooldown.
Masque:UpdateCharge(Button)
```

## [Reference][Top]

### Signature

```lua
{Masque}:UpdateCharge({Button})
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | The button object whose charge cooldown needs to be updated. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
