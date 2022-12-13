<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)
- [History](#history)

</p></details>

## [Overview][Top]

The `GetOptions` method of the [Group API] returns an [AceConfig-3.0] options table for the group.

#### Example

```lua
local Options = MSQ_Group:GetOptions()
```

## [Reference][Top]

### Signature

```lua
{Options} = {Group}:GetOptions([Order])
```

### Parameters

| Parameter | Type | Required | Description |
| :-------- | :--: | :------: | :---------- |
| `Order` | _number_ | No | A number indicating the display order of the options. |

### Returns

| Return | Type | Description |
| :----- | :--: | :---------- |
| `Options` | _table_ | An [AceConfig-3.0] options table for the group. |

## [History][Top]

**8.2.5** `80200`

- Added the `Order` parameter.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)

[AceConfig-3.0]: https://www.wowace.com/projects/ace3 (Ace3 @ WoW Ace)
