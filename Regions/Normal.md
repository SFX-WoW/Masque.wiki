<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `Normal` region is the artwork that frames the [`Icon`](Icon "Regions / Icon") region.

<details open>
<summary><strong>Notes</strong></summary><p>

- By default, this region is only available to Action, Item and Pet buttons. Masque extends this support to all button types.
- If an empty texture and/or color are specified in the skin, they will be used whenever Masque detects that a button is empty.
- If [button states](Button-States "API / Button States") are enabled, this region is hidden and the [`Pushed`][Pushed] region is shown whenever a button is pressed.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| [`BlendMode`](Attributes#BlendMode "Attributes / BlendMode") | `BLEND` |
| [`Color`](Attributes#Color "Attributes / Color") | `1, 1, 1, 1` |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `ARTWORK` |
| [`DrawLevel`](Attributes#DrawLevel "Attributes / DrawLevel") | `0` |
| [`EmptyColor`](Attributes#EmptyColor "Attributes / EmptyColor") | `1, 1, 1, 0.5` |
| [`EmptyCoords`](Attributes#EmptyCoords "Attributes / EmptyCoords") | `0, 1, 0, 1` |
| [`EmptyTexture`](Attributes#EmptyTexture "Attributes / EmptyTexture") | `Interface\Buttons\UI-Quickslot2` |
| [`Height`](Attributes#Height "Attributes / Height") | `66`\* |
| [`Hide`](Attributes#Hide "Attributes / Hide") | `false` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0`\* |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `false` |
| [`TexCoords`](Attributes#TexCoords "Attributes / TexCoords") | `0, 1, 0, 1` |
| [`Texture`](Attributes#Texture "Attributes / Texture") | `Interface\Buttons\UI-Quickslot2` |
| [`Textures`](Attributes#Textures "Attributes / Textures") | `nil` |
| [`UseStates`](Attributes#UseStates "Attributes / UseStates") | `false` |
| [`Width`](Attributes#Width "Attributes / Width") | `66`\* |

_\* These values may vary between button types. See the [Default skin](https://github.com/SFX-WoW/Masque/blob/main/Skins/Default.lua) for details._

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

### Hooks

The following is a list of related methods that Masque hooks along with descriptions of those hooks.

| Method | Types | Description |
| :----- | :---- | :---------- |
| `SetNormalTexture` | Action, Item, Pet | Allows Masque to update the texture. |

### Region Access

Due to the ability of skins to disable button states, this region may not be available through the `GetNormalTexture` button method. Instead, use Masque's [`GetNormal`](GetNormal "API / GetNormal") API method.

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Type | Key | Name | Function |
| :--- | :-- | :--- | :------- |
| Action | `NormalTexture` | `NormalTexture` | `GetNormalTexture` |
| Item | - | `NormalTexture` | `GetNormalTexture` |
| Pet | - | `NormalTexture2` | `GetNormalTexture` |

[//]: # (Links)

[Top]: #Top (Top of the Page)
[Pushed]: Pushed (Regions / Pushed)
