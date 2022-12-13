<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `Group` method of [Masque's API] returns a reference to a new or existing group object. This reference can then be used to interact with Masque's [Group API].

#### Example

```lua
-- Establish a reference to Masque.
local Masque, MSQ_Version = LibStub("Masque", true)

-- Create or return a group object.
local MSQ_Group = Masque:Group("Addon", "Bar 1")
```

## [Reference][Top]

### Signature

```lua
{Group} = {Masque}:Group("Addon" [, "Group" [, "StaticID"]])
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Addon` | _string_ | Yes | The name of the add-on that the group is assigned to. |
| `Group` | _string_ | No | The name of the sub-group that buttons are assigned to. |
| `StaticID` | _string_ | No | A static string identifier that allows the group to be renamed. |

<details open>
<summary><strong>Notes</strong></summary><p>

- Groups must have a `StaticID` in order to be capable of being renamed.

</p></details>

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `Group` | _table_ | A new or existing group object. |

## [History][Top]

**8.2.5** `80200`

- Replaced `IsActionBar` with `StaticID` as the third parameter.

**7.2.2** `70200`

- Added `IsActionBar` as the third parameter.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
[Masque's API]: Masque-API (Masque API Reference)
