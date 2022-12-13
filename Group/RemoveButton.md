<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `RemoveButton` method of the [Group API] removes a button from the calling group and then applies a default skin to the button's regions.

#### Example

```lua
MSQ_Group:RemoveButton(Button1)
```

<details open>
<summary><strong>Notes</strong></summary><p>

- If the group is enabled, the default skin of the add-on will be applied prior to the removal of the button, if one is supplied. If no add-on skin is available, the default skin will be applied.
- The removal of the button is permanent, so this method should only be called if the button will no longer be eligible to be skinned by Masque.
- To move a button to another group, use [`AddButton`] on the new group, which will reassign the button to that group and apply its skin settings.

</p></details>

## [Reference][Top]

### Signature

```lua
{Group}:RemoveButton({Button})
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | The button object to remove from the group. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
[`AddButton`]: AddButton (Group / AddButton&lpar;&rpar;)
