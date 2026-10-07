<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `SetFrameSize` method of the [Group API] sets internal width and height values for the group or button. **Masque** uses these values for scaling instead of calling `GetSize` to avoid issues with secret values.

#### Example

```lua
MSQ_Group:SetFrameSize(45, 45)
```

<details open>
<summary><strong>Notes</strong></summary><p>

- This method is only necessary for groups whose frames have the potential to return secret values when their `GetSize` method is called.
- **Masque** will handle frames without secret sizes automatically.

</p></details>

## [Reference][Top]

### Signature

```lua
{Group}:GetFrameSize(Width, Height [, {Button} [, SetOnly ]])
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Width` | _number_ | Yes | The width of the button. |
| `Height` | _number_ | Yes | The height of the button. |
| `Button` | _table_ | No | A reference to the button object to be affected. |
| `SetOnly` | _boolean_ | No | Skip the reskinning of the group/button. |

<details open>
<summary><strong>Notes</strong></summary><p>

- `Width` and `Height` **cannot** be secret values.
- If `Button` is passed and is part of the group, only that button will be affected. Otherwise, all of group's buttons will be affected.

</p></details>

## [History][Top]

**12.1.1** `API: 120000`

- Method added.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
