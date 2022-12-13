<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `ReSkin` method of the [Group API] reapplies the calling group's skin settings to its buttons.

#### Example

```lua
-- Refresh a group's skin without firing a callback.
MSQ_Group:ReSkin(true)

-- Refresh a button's skin.
MSQ_Group:ReSkin(Button1)
```

<details open>
<summary><strong>Notes</strong></summary><p>

- This method can be used to counter any changes made by an add-on that may affect Masque's settings.
- This method can be used to refresh the skin on a single button by passing the button as an argument.
- This method does not re-skin sub-groups.

</p></details>

## [Reference][Top]

### Signature

```lua
{Group}:ReSkin([Silent or {Button}])
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | No | Refreshes the skin on the passed button. |
| `Silent` | _boolean_ | No | Determines whether the add-on or group callback is fired. |

<details open>
<summary><strong>Notes</strong></summary><p>

- If a button is passed, it must be registered with the calling group.
- This method accepts a _boolean_ _**or**_ a _table_. If `true` is passed, the group's skin will be refreshed without firing a callback. If a button is passed, only that button's skin will be refreshed.

</p></details>

## [History][Top]

**9.0.4** `90002`

- Added the ability to refresh a single button by passing the button.

**8.2.5** `80200`

- Added the `Silent` parameter to allow for bypassing the group's callback.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
