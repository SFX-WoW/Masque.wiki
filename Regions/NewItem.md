<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `NewItem` region is the texture that appears when a new item has been added to a bag slot.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to Item buttons.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| `Atlas`\* | `bags-glow-white` |
| [`BlendMode`](Attributes#BlendMode "Attributes / BlendMode") | `ADD` |
| [`Color`](Attributes#Color "Attributes / Color") | `1, 1, 1, 1` |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `OVERLAY` |
| [`DrawLevel`](Attributes#DrawLevel "Attributes / DrawLevel") | `2` |
| [`Height`](Attributes#Height "Attributes / Height") | `38` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0` |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `false` |
| [`TexCoords`](Attributes#TexCoords "Attributes / TexCoords") | - |
| [`Texture`](Attributes#Texture "Attributes / Texture") | - |
| [`Width`](Attributes#Width "Attributes / Width") | `38` |

_\* This value may vary depending on the quality of the item._

## [API Usage][Top]

### Methods

The following is a list of methods that are used by Masque to apply skin settings to this region.

| Method |
| :----- |
| `ClearAllPoints` |
| `SetAtlas` |
| `SetBlendMode` |
| `SetDrawLayer` |
| `SetPoint` |
| `SetSize` |
| `SetTexCoord` |
| `SetTexture` |
| `SetVertexColor` |

### Hooks

The following is a list of related methods that Masque hooks along with descriptions of those hooks.

| Method | Types | Description |
| :----- | :---- | :---------- |
| `SetAtlas` | Item | Allows Masque to update the texture. |

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Type | Key | Name |
| :--- | :-- | :--- |
| Action | `NewItemTexture` | - |
| Pet | `NewItemTexture` | - |

[//]: # (Links)

[Top]: #Top (Top of the Page)
