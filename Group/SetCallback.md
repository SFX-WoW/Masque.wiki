<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

> _**WARNING:** This method has been deprecated and will be removed in a future update._

The `SetCallback` method of the [Group API] registers a callback at the group level.

#### Examples

##### Function

```lua
-- Uses a local function and returns the GroupID.
local function func(GroupID, Group, SkinID, Backdrop, Shadow, Gloss, Colors, Disabled)
  -- Do stuff.
end

MSQ_Group:SetCallback(func)
```

##### Method

```lua
-- Uses a table method and returns the group object.
function tbl.func(self, obj, Group, SkinID, Backdrop, Shadow, Gloss, Colors, Disabled)
  -- Do stuff.
end

MSQ_Group:SetCallback(tbl.func, tbl, true)
```

<details open>
<summary><strong>Notes</strong></summary><p>

- Callbacks registered to a group will only be fired when that group's skin settings change.
- If `true` is passed as the third parameter, the first parameter of the callback will be the group object that fired the callback. Otherwise, the group's string `ID` field is returned.

</p></details>

## [Reference][Top]

### Signature

```lua
{Group}:SetCallback(func [, {arg} [, selfCB]])
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `func` | _function_ | Yes | A reference to the function or method to be called. |
| `arg` | _table_ | - | A reference to the table containing `func`. Required if a method is passed. |
| `selfCB` | _boolean_ | No | Determines whether the group object or the _string_ `GroupID` is returned as the first parameter of the callback function. |

<details open>
<summary><strong>Notes</strong></summary><p>

- If `func` is a reference to a table method, `arg` is required.

</p></details>

### Callback

#### Signature

```lua
func = function("GroupID" or {obj}, "Group", "SkinID", Backdrop, Shadow, Gloss, {Colors}, Disabled) end
```

#### Parameters

| Parameter | Type | Description |
| :----- | :--: | :---------- |
| `GroupID` | _string_ | The internal ID of the add-on or group whose callback was fired. |
| `obj` | _table_ | The group object that fired the callback. |
| `Group` | _string_ | The name of the group that fired the callback. |
| `SkinID` | _string_ | The name of the skin assigned to the group. |
| `Backdrop` | _boolean_ | Whether a Backdrop is assigned to the group. |
| `Shadow` | _boolean_ | Whether a Shadow is assigned to the group. |
| `Gloss` | _boolean_ | Whether a Gloss is assigned to the group. |
| `Colors` | _table_ | A table containing the color settings. |
| `Disabled` | _boolean_ | Whether the group is disabled. |

## [History][Top]

**10.0.2** `100002`

- Added the `selfCB` parameter.

**8.2.5** `80200`

- Method added.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
