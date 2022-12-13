<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `SetEmpty` method of [Masque's API] notifies Masque of a button's empty status.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Set Button1 as empty.
Masque:SetEmpty(Button1, true)

-- Set Button1 as active.
Masque:SetEmpty(Button1)
```

<details open>
<summary><strong>Notes</strong></summary><p>

- By default, Masque hooks into the [`Icon`](Icon "Regions / Icon") region's `Hide` and `Show` methods to detect when a button is empty or active. Therefore, this method is only necessary if an author is using an alternate method of handling these states.

</p></details>

## [Reference][Top]

### Signature

```lua
{Masque}:SetEmpty({Button} [, IsEmpty])
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | The button object whose empty status is to be set. |
| `IsEmpty` | _boolean_ | No | Whether the button is empty. |

## [History][Top]

**8.5.2** `80200`

- Method added.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
