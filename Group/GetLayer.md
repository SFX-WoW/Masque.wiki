<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `GetLayer` method of the [Group API] returns the requested region from the specified button.

#### Example

```lua
local Highlight1 = MSQ_Group:GetLayer(Button1, "Highlight")
```

<details open>
<summary><strong>Notes</strong></summary><p>

- This method only works for buttons that are registered with the calling group.
- This method does not work with the `Backdrop`, `Gloss`, `Normal` or `Shadow` regions. See the [Masque API] section for methods to interact with those regions.

</p></details>

## [Reference][Top]

### Signature

```lua
{Region} = {Group}:GetLayer({Button}, "Layer")
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | The button object to get the region from. |
| `Layer` | _string_ | Yes | The name of the region to return. |

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `Region` | _table_ | The region object specified by `Layer` associated with `Button`. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque API]: Masque-API (Masque API Reference)
[Group API]: Group-API (Group API Reference)
