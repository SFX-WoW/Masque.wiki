<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `GetColor` method of the [Group API] returns a set of color values assigned to the specified region.

#### Example

```lua
local r, g, b, a = MSQ_Group:GetColor("Highlight")
```

<details open>
<summary><strong>Notes</strong></summary><p>

- The values returned from this method may not be the same as those currently assigned to the specified region.
- This method first attempts to return the color values assigned to calling group. If those aren't available, it then attempts to pull them from the calling group's skin. If neither the group nor the skin have colors assigned to the specified region, the values `1, 1, 1, 1` are returned.

</p></details>

## [Reference][Top]

### Signature

```lua
r, g, b, a = {Group}:GetColor("Layer")
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Layer` | _string_ | Yes | The name of the region to return colors for. |

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `r` | _number_ | The red color value assigned to the region. |
| `g` | _number_ | The green color value assigned to the region. |
| `b` | _number_ | The blue color value assigned to the region. |
| `a` | _number_ | The alpha value assigned to the region. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
