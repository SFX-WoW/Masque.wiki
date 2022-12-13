<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `AddButton` method of the [Group API] adds a button to the calling group and then applies the group's skin settings to the button's regions.

#### Example

```lua
MSQ_Group:AddButton(Button1, Button1.__Regions, "Aura")
```

<details open>
<summary><strong>Notes</strong></summary><p>

- If the button is currently assigned to another group, it and its regions are reassigned to the calling group.
- If the calling group is disabled, no skin settings will be applied.

</p></details>

## [Reference][Top]

### Signature

```lua
{Group}:AddButton({Button} [, {Regions} [, "Type" [, Strict ]]])
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | A reference to the button object to be skinned. |
| `Regions` | _table_ | No | A table containing references to the button's regions that are to be skinned. |
| `Type` | _string_ | No | The [type](Button-Types) of button being passed. |
| `Strict` | _boolean_ | No | Limits skinning to the regions passed in the `Regions` table. |

<details open>
<summary><strong>Notes</strong></summary><p>

- The `Regions` table is only optional if the button is derived from a native template, eg. `ActionButtonTemplate`, or uses the same region naming conventions.
- Not passing a `Regions` table will increases Masque's overhead as it has to first locate any missing regions.
- The `Regions` table may be passed as an element of the button if assigned to the `.__Regions` field.
- The `Type` parameter is used to determine which regions to search for if unavailable in the `Regions` table. If `Type` is not set, Masque will attempt to determine the type. Failing that, it will iterate _all_ regions for _all_ types.

</p></details>

## [History][Top]

**8.2.5** `80200`

- Added the `Type` and `Strict` parameters.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
