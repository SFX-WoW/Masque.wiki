<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `SetName` method of the [Group API] changes the name of the calling group and updates Masque's GUI accordingly.

#### Example

```lua
MSQ_Group:SetName("Auras")
```

<details open>
<summary><strong>Notes</strong></summary><p>

- This method is only available to groups that have set a `StaticID`.

</p></details>

## [Reference][Top]

### Signature

```lua
{Group}:SetName("Name")
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Name` | _string_ | Yes | The name to apply to the group. |

## [History][Top]

**8.2.5** `80200`

- Method added.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
