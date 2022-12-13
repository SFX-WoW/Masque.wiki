<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `Cooldown` region is the animation frame that appears when an ability or item is on cooldown.

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| [`Color`](Attributes#Color "Attributes / Color") | `0, 0, 0, 0.8` |
| [`EdgeTexture`](Attributes#EdgeTexture "Attributes / EdgeTexture") | `Interface\Cooldown\edge` |
| [`Height`](Attributes#Height "Attributes / Height") | `36` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0` |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`PulseTexture`](Attributes#PulseTexture "Attributes / PulseTexture") | `Interface\Cooldown\star4` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `false` |
| [`Texture`](Attributes#Texture "Attributes / Texture") | - |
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
| `SetSwipeColor` |
| `SetSwipeTexture` |
| `SetUseCircularEdge` |

### Hooks

The following is a list of related methods that Masque hooks along with descriptions of those hooks.

| Method | Types | Description |
| :----- | :---- | :---------- |
| `SetEdgeTexture` | Action, Item, Pet | Allows Masque to update the edge texture. |
| `SetSwipeColor` | Action, Item, Pet | Allows Masque to update the swipe color. |

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Type | Key | Name |
| :--- | :-- | :--- |
| Action | `cooldown` | `Cooldown` |
| Item | `cooldown` | `Cooldown` |
| Pet | `cooldown` | `Cooldown` |

[//]: # (Links)

[Top]: #Top (Top of the Page)
