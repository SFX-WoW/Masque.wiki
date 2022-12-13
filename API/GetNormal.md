<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `GetNormal` method of [Masque's API] returns the `Normal` texture currently assigned to a button.

#### Example

```lua
-- Establish a reference to Masque.
local Masque = LibStub("Masque", true)

-- Get the Normal texture.
local Normal = Masque:GetNormal(Button)
```

<details open>
<summary><strong>Notes</strong></summary><p>

- In most cases, Masque creates a new `Normal` texture object to bypass some of the game's built-in button state changes. This method will allow access to the texture object that's currently in use by Masque.

</p></details>

## [Reference][Top]

### Signature

```lua
{Normal} = {Masque}:GetNormal({Button})
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Button` | _table_ | Yes | The button object to retrieve the `Normal` texture from. |

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `Normal` | _table_ | The `Normal` texture object assigned to `Button`. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Masque's API]: Masque-API (Masque API Reference)
