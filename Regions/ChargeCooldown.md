<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `ChargeCooldown` region is the animation frame that appears when an ability or item with charges is on cooldown.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to Action and Pet buttons.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| [`EdgeTexture`](Attributes#EdgeTexture "Attributes / EdgeTexture") | `Interface\Cooldown\edge` |
| [`Height`](Attributes#Height "Attributes / Height") | `36` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0` |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`PulseTexture`](Attributes#PulseTexture "Attributes / PulseTexture") | `Interface\Cooldown\star4` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `true` |
| [`Width`](Attributes#Width "Attributes / Width") | `36` |

## [API Usage][Top]

### Methods

The following is a list of methods that are used by Masque to apply skin settings to this region.

| Method |
| :----- |
| `ClearAllPoints` |
| `SetPoint` |
| `SetSize` |
| `SetBlingTexture` |
| `SetDrawBling` |
| `SetEdgeTexture` |
| `SetUseCircularEdge` |

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Type | Key | Name |
| :--- | :-- | :--- |
| Action | `chargeCooldown` | - |
| Pet | `chargeCooldown` | - |

[//]: # (Links)

[Top]: #Top (Top of the Page)
