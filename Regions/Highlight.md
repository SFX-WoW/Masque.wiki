<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `Highlight` region is the texture that appears when a button is moused over.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to Action, Item and Pet buttons.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| [`BlendMode`](Attributes#BlendMode "Attributes / BlendMode") | `ADD` |
| [`Color`](Attributes#Color "Attributes / Color") | `1, 1, 1, 1` |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `HIGHLIGHT` |
| [`DrawLevel`](Attributes#DrawLevel "Attributes / DrawLevel") | `0` |
| [`Height`](Attributes#Height "Attributes / Height") | `36` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0` |
| [`Mask`](Mask "Regions / Mask") | - |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `false` |
| [`TexCoords`](Attributes#TexCoords "Attributes / TexCoords") | `0, 1, 0, 1` |
| [`Texture`](Attributes#Texture "Attributes / Texture") | `Interface\Buttons\UI-Quickslot2` |
| [`UseColor`](Attributes#UseColor "Attributes / UseColor") | `false` |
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
| `SetDrawLayer` |
| `SetPoint` |
| `SetSize` |
| `SetTexCoord` |
| `SetTexture` |
| `SetVertexColor` |

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Type | Key | Name | Function |
| :--- | :-- | :--- | :------- |
| Action | - | - | `GetHighlightTexture` |
| Item | - | - | `GetHighlightTexture` |
| Pet | - | - | `GetHighlightTexture` |

[//]: # (Links)

[Top]: #Top (Top of the Page)
