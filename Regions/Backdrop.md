<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `Backdrop` region is the artwork that appears behind all other regions.

<details open>
<summary><strong>Notes</strong></summary><p>

- By default, this region is only available to MultiBar buttons. Masque extends this support to all button types.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| [`BlendMode`](Attributes#BlendMode "Attributes / BlendMode") | `BLEND` |
| [`Color`](Attributes#Color "Attributes / Color") | `1, 1, 1, 0.4` |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `BACKGROUND` |
| [`DrawLevel`](Attributes#DrawLevel "Attributes / DrawLevel") | `-1` |
| [`Height`](Attributes#Height "Attributes / Height") | `66` |
| [`Hide`](Attributes#Hide "Attributes / Hide") | `false` |
| [`Mask`](Mask "Regions / Mask") | - |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0` |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `false` |
| [`TexCoords`](Attributes#TexCoords "Attributes / TexCoords") | `0, 1, 0, 1` |
| [`Texture`](Attributes#Texture "Attributes / Texture") | `Interface\Buttons\UI-Quickslot` |
| [`UseColor`](Attributes#UseColor "Attributes / UseColor") | `false` |
| [`Width`](Attributes#Width "Attributes / Width") | `66` |

## [API Usage][Top]

### Methods

The following is a list of methods that are used by Masque to apply skin settings to this region.

| Method |
| :----- |
| `AddMaskTexture` |
| `ClearAllPoints` |
| `Hide` |
| `RemoveMaskTexture` |
| `SetBlendMode` |
| `SetColorTexture` |
| `SetDrawLayer` |
| `SetParent` |
| `SetPoint` |
| `SetSize` |
| `SetTexCoord` |
| `SetTexture` |
| `SetVertexColor` |
| `Show` |

### Region Access

Due to the custom nature of this region, use Masque's [`GetBackdrop`](GetBackdrop "API / GetBackdrop") API method to gain access to it.

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Type | Key | Name |
| :--- | :-- | :--- |
| Action | - | `FloatingBG`\* |

\* _Only available in `MultiBarButtonTemplate`._

[//]: # (Links)

[Top]: #Top (Top of the Page)
