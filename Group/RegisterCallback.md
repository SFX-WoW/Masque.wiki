<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `RegisterCallback` method of the [Group API] registers a callback at the group level.

#### Examples

##### Function

```lua
-- Uses a local function.
local function func(Group, Option, Value)
  -- Do stuff.
end

MSQ_Group:RegisterCallback(func)
```

##### Method

```lua
-- Uses a table method.
function tbl.func(self, Group, Option, Value)
  -- Do stuff.
end

MSQ_Group:RegisterCallback(tbl.func, tbl)
```

<details open>
<summary><strong>Notes</strong></summary><p>

- Callbacks registered to a group will only be fired when that group's skin settings change.

</p></details>

## [Reference][Top]

### Signature

```lua
{Group}:RegisterCallback(func [, {arg})
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `func` | _function_ | Yes | A reference to the function or method to be called. |
| `arg` | _table_ | - | A reference to the table containing `func`. Required if a method is passed. |

<details open>
<summary><strong>Notes</strong></summary><p>

- If `func` is a reference to a table method, `arg` is required.

</p></details>

### Callback

#### Signature

```lua
func = function([self,] {Group}, "Option", Value) end
```

#### Parameters

| Parameter | Type | Description |
| :----- | :--: | :---------- |
| `{Group}` | _table_ | The group object that fired the callback. |
| `"Option"` | _string_ | The name of the setting that was changed. |
| `Value` | _boolean_ | The value that `Option` was changed to. |

#### Returns

The following table lists the possible callback returns. This will allow authors to target specific settings and their respect values.

| Setting Name | Value Type |
| :----- | :--: |
| `"Backdrop"` | _boolean_ |
| `"Disabled"` | _boolean_ |
| `"Gloss"` | _boolean_ |
| `"Pulse"` | _boolean_ |
| `"Reset"` | _boolean_ |
| `"Scale"` | _number_ |
| `"Shadow"` | _boolean_ |
| `"SkinID"` | _string_ |
| `"UseScale"` | _boolean_ |

## [History][Top]

**10.0.7** `100007`

- Method added.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
