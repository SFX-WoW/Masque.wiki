<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `GetGroupByID` method of [Masque's API] returns a reference to a group object. This reference can then be used to interact with Masque's [Group API].

#### Example

```lua
-- Establish a reference to Masque.
local Masque, MSQ_Version = LibStub("Masque", true)

-- Return a group object.
local MSQ_Group = Masque:GetGroupByID("StaticID")
```

## [Reference][Top]

### Signature

```lua
{Group} = {Masque}:GetGroupByID("StaticID")
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `StaticID` | _string_ | Yes | The static string identifier assigned to the group. |

<details open>
<summary><strong>Notes</strong></summary><p>

- This method only works with groups that are assigned a `StaticID`.

</p></details>

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `Group` | _table_ | The group object associated with `StaticID`. |

## [History][Top]

**10.0.0** `100000`

- Method added.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
[Masque's API]: Masque-API (Masque API Reference)
