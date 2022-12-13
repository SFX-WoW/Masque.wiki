<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `Border` region is the colored texture that appears on equipped items on Action buttons, as well as the border for Debuff and Enchant buttons.

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| [`BlendMode`](Attributes#BlendMode "Attributes / BlendMode")\* | `ADD` |
| [`Color`](Attributes#Color "Attributes / Color")\* | `1, 1, 1, 1` |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `OVERLAY` |
| [`DrawLevel`](Attributes#DrawLevel "Attributes / DrawLevel") | `1` |
| [`Height`](Attributes#Height "Attributes / Height")\* | `62` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0` |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `false` |
| [`TexCoords`](Attributes#TexCoords "Attributes / TexCoords")\* | `0, 1, 0, 1` |
| [`Texture`](Attributes#Texture "Attributes / Texture")\* | `Interface\Buttons\UI-ActionButton-Border` |
| [`Width`](Attributes#Width "Attributes / Width")\* | `62` |

_\* These values may vary between button types. See the [Default skin](https://github.com/SFX-WoW/Masque/blob/main/Skins/Default.lua) for details._

## [API Usage][Top]

### Methods

The following is a list of methods that are used by Masque to apply skin settings to this region.

| Method |
| :----- |
| `ClearAllPoints` |
| `SetBlendMode` |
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
| Action | `Border` | `Border` |
| Debuff | `Border`\* | `Border` |
| Enchant | `Border`\* | `Border` |
| Pet | `Border` | `Border` |

_\* Retail only._

[//]: # (Links)

[Top]: #Top (Top of the Page)
