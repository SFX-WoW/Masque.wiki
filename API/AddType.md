<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `AddType` method of [Masque's API] adds a custom button type to Masque.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Add a custom type.
Masque:AddType("Custom", {"Icon", "Cooldown"}, "Aura")
```

## [Reference][Top]

### Signature

```lua
{Masque}:AddType("Name", {List} [, "Type"])
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Name` | _string_ | Yes | A _unique_ name for the type. |
| `List` | _table_ | Yes | An _indexed_ table containing a list of regions to be skinned. |
| `Type` | _string_ | No | The name of the default type that the new type is based on. |

<details open>
<summary><strong>Notes</strong></summary><p>

- The `Name` parameter _must_ be a unique string.
- The `List` parameter _must_ be an indexed table.
- The `Type` parameter should be set to a default type to ensure that Masque uses the proper settings. This is essential for buttons that inherit from native templates.

</p></details>

## [History][Top]

- **9.0.2**
  - Added the `Type` parameter.
- **8.2.5**
  - Method added.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
