<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `Gloss` region is a custom region that adds a shine effect to a button.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is hidden on empty buttons.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :-----: |
| [`BlendMode`](Attributes#BlendMode "Attributes / BlendMode") | `BLEND` |
| [`Color`](Attributes#Color "Attributes / Color") | `1, 1, 1, 1` |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `OVERLAY` |
| [`DrawLevel`](Attributes#DrawLevel "Attributes / DrawLevel") | `0` |
| [`Height`](Attributes#Height "Attributes / Height") | `36` |
| [`Hide`](Attributes#Hide "Attributes / Hide") | `true` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0` |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `false` |
| [`TexCoords`](Attributes#TexCoords "Attributes / TexCoords") | `0, 1, 0, 1` |
| [`Texture`](Attributes#Texture "Attributes / Texture") | `nil` |
| [`Width`](Attributes#Width "Attributes / Width") | `36` |

## [API Usage][Top]

### Methods

The following is a list of methods that are used by Masque to apply skin settings to this region.

| Method |
| :----- |
| `ClearAllPoints` |
| `Hide` |
| `SetBlendMode` |
| `SetDrawLayer` |
| `SetParent` |
| `SetPoint` |
| `SetSize` |
| `SetTexCoord` |
| `SetTexture` |
| `SetVertexColor` |
| `Show` |

### Region Access

Due to the custom nature of this region, use Masque's [`GetGloss`](GetGloss "API / GetGloss") API method to gain access to it.

[//]: # (Links)

[Top]: #Top (Top of the Page)
