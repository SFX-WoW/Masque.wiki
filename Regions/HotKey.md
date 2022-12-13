<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `HotKey` region is the text that displays the current keyboard assignment.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to Action and Pet buttons.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `ARTWORK` |
| [`Height`](Attributes#Height "Attributes / Height") | `10` |
| [`JustifyH`](Attributes#JustifyH "Attributes / JustifyH") | `RIGHT` |
| [`JustifyV`](Attributes#JustifyV "Attributes / JustifyV") | `MIDDLE` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `1`\* |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `-3`\* |
| [`Point`](Attributes#Point "Attributes / Point") | `TOPRIGHT` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `TOPRIGHT` |
| [`Width`](Attributes#Width "Attributes / Width") | `36` |

_\* These values may vary between button types. See the [Default skin](https://github.com/SFX-WoW/Masque/blob/main/Skins/Default.lua) for details._

## [API Usage][Top]

### Methods

The following is a list of methods that are used by Masque to apply skin settings to this region.

| Method |
| :----- |
| `ClearAllPoints` |
| `SetDrawLayer` |
| `SetJustifyH` |
| `SetJustifyV` |
| `SetPoint` |
| `SetSize` |

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Type | Key | Name |
| :--- | :-- | :--- |
| Action | `HotKey` | `HotKey` |
| Pet | `HotKey` | `HotKey` |

[//]: # (Links)

[Top]: #Top (Top of the Page)
