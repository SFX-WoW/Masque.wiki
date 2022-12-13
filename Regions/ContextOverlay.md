<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `ContextOverlay` region is the color or texture that appears over items that don't meet contextual criteria.

<details open>
<summary><strong>Notes</strong></summary><p>

- An example of this region's effect can be demonstrated at the scrapper.
- This region is only available to Item buttons.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| [`BlendMode`](Attributes#BlendMode "Attributes / BlendMode") | `BLEND` |
| [`Color`](Attributes#Color "Attributes / Color") | `0, 0, 0, 0.8` |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `OVERLAY` |
| [`DrawLevel`](Attributes#DrawLevel "Attributes / DrawLevel") | `4` |
| [`Height`](Attributes#Height "Attributes / Height") | `36` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0` |
| [`Mask`](Mask "Regions / Mask") | - |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `true` |
| [`TexCoords`](Attributes#TexCoords "Attributes / TexCoords") | `0, 1, 0, 1` |
| [`Texture`](Attributes#Texture "Attributes / Texture") | - |
| [`UseColor`](Attributes#UseColor "Attributes / UseColor") | `true` |
| [`Width`](Attributes#Width "Attributes / Width") | `36` |

## [API Usage][Top]

### Methods

The following is a list of methods that are used by Masque to apply skin settings to this region.

| Method |
| :----- |
| `AddMaskTexture` |
| `ClearAllPoints` |
| `RemoveMaskTexture` |
| `SetBlendMode` |
| `SetColorTexture` |
| `SetDrawLayer` |
| `SetPoint` |
| `SetSize` |
| `SetTexCoord` |
| `SetTexture` |
| `SetVertexColor` |

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Type | Key | Name |
| :--- | :-- | :--- |
| Item | `ItemContextOverlay` | - |

[//]: # (Links)

[Top]: #Top (Top of the Page)
