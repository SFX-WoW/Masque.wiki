<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

> _**WARNING:** This method has been deprecated and will be removed in a future update._

## [Overview][Top]

The `Register` method of [Masque's API] registers a callback at the add-on level. This callback is fired whenever a skin or state has changed within its group or groups.

#### Examples

##### Function

```lua
-- Establish a reference to Masque.
local Masque, MSQ_Version = LibStub("Masque", true)

local function func(Addon, Group, SkinID, Backdrop, Shadow, Gloss, Colors, Disabled)
  -- Do stuff.
end

Masque:Register("Addon", func)
```

##### Method

```lua
-- Establish a reference to Masque.
local Masque, MSQ_Version = LibStub("Masque", true)

function obj.func(self, Addon, Group, SkinID, Backdrop, Shadow, Gloss, Colors, Disabled)
  -- Do stuff.
end

Masque:Register("Addon", obj.func, obj)
```

<details open>
<summary><strong>Notes</strong></summary><p>

- Any callbacks registered in this manner will be fired _every_ time _any_ group's settings have changed. To limit the firing of callbacks to a specific group, use the [`SetCallback`](SetCallback "Group / SetCallback()") method of the [Group API].

</p></details>

## [Reference][Top]

### Signature

```lua
{Masque}:Register("Addon", func [, {arg}])
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Addon` | _string_ | Yes | The name of the add-on registering the callback. |
| `func` | _function_ | Yes | A reference to the function or method to be called. |
| `arg` | _table_ | - | A reference to the table containing `func`. Required if a method is passed. |

### Callback

#### Signature

```lua
func = function("Addon", "Group", "SkinID", Backdrop, Shadow, Gloss, {Colors}, Disabled) end
```

#### Parameters

| Parameter | Type | Description |
| :----- | :--: | :---------- |
| `Addon` | _string_ | The name of the add-on whose callback was fired. |
| `Group` | _string_ | The name of the group that fired the callback. |
| `SkinID` | _string_ | The name of the skin assigned to the group. |
| `Backdrop` | _boolean_ | Whether a Backdrop is assigned to the group. |
| `Shadow` | _boolean_ | Whether a Shadow is assigned to the group. |
| `Gloss` | _boolean_ | Whether a Gloss is assigned to the group. |
| `Colors` | _table_ | A table containing the color settings. |
| `Disabled` | _boolean_ | Whether the group is disabled. |

## [History][Top]

**8.2.5** `80200`

- Signature updated:

```lua
func = function("Addon", "Group", "SkinID", Backdrop, Shadow, Gloss, {Colors}, Disabled) end
```

**6.0.0** `60000`

- Signature updated:

```lua
func = function("Addon", "Group", "SkinID", Gloss, Backdrop, {Colors}, Disabled) end
```

**5.0.387** `50001`

- Signature updated:

```lua
func = function("Addon", "Group", "SkinID", Gloss, Backdrop, {Colors}) end
```

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
[Group API]: Group-API (Group API Reference)
