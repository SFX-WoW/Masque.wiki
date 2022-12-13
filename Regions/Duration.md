<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `Duration` region is the text that displays the remaining time left on an aura.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to Aura/Buff, Debuff and Enchant buttons.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `ARTWORK` |
| [`Height`](Attributes#Height "Attributes / Height") | `10` |
| [`JustifyH`](Attributes#JustifyH "Attributes / JustifyH") | `CENTER` |
| [`JustifyV`](Attributes#JustifyV "Attributes / JustifyV") | `MIDDLE` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `-1.5` |
| [`Point`](Attributes#Point "Attributes / Point") | `TOP` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `BOTTOM` |
| [`Width`](Attributes#Width "Attributes / Width") | `36` |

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
| Aura/Buff | `duration` | `Duration` |
| Debuff | `duration` | `Duration` |
| Enchant | `duration` | `Duration` |

[//]: # (Links)

[Top]: #Top (Top of the Page)
