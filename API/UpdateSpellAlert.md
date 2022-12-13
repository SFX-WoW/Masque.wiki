<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `UpdateSpellAlert` method of [Masque's API] tells Masque to reapply skin settings to a spell alert.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Update the spell alert.
Masque:UpdateSpellAlert(Button)
```

## [Reference][Top]

### Signature

```lua
{Masque}:UpdateSpellAlert({Button})
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | The button object whose spell alert needs to be updated. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
