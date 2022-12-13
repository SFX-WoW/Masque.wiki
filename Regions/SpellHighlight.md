<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `SpellHighlight` region is the texture that appears over an ability when its entry in the spell book is hovered over.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to **Action** buttons and their derivatives.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | [Classic] | [Modern] |
| :--- | :--- | :--- |
| [`Anchor`][SetPoint] | - | - |
| [`Atlas`][SetAtlas] | [`bags-newitem`][Atlas_Classic] | [`UI-HUD-ActionBar-IconFrame-Mouseover`][Atlas_Retail] |
| [`BlendMode`][SetBlendMode] | `ADD` | `ADD` |
| [`Color`][SetVertexColor] | `1, 1, 1, 1` | `1, 1, 1, 0.4` |
| [`DrawLayer`][SetDrawLayer] | `OVERLAY` | `OVERLAY` |
| [`DrawLevel`][SetDrawLayer] | `1` | `1` |
| [`Height`][SetSize] | `44` | `36` |
| [`OffsetX`][SetPoint] | `0` | `0.5` |
| [`OffsetY`][SetPoint] | `0` | `0` |
| [`Point`][SetPoint] | `CENTER` | `CENTER` |
| [`RelPoint`][SetPoint] | `CENTER` | `CENTER` |
| [`SetAllPoints`][SetAllPoints] | - | - |
| [`TexCoords`][SetTexCoord] | `0, 1, 0, 1` | `0, 1, 0, 1` |
| [`Texture`][SetTexture] | - | - |
| [`UseAtlasSize`][SetAtlas] | `false` | `false`* |
| [`Width`][SetSize] | `44` | `37` |

<details open>
<summary><strong>Notes</strong></summary><p>

- These are the values used by **Masque** for **Action** buttons in the respective _Blizzard_ skin and may not reflect the default values of the base game.

</p></details>

## [API Usage][Top]

### Methods

The following is a list of methods that may be used by **Masque** to apply skin settings to this region.

| Method |
| :--- |
| [`ClearAllPoints`][ClearAllPoints] |
| [`SetAllPoints`][SetAllPoints] |
| [`SetAtlas`][SetAtlas] |
| [`SetBlendMode`][SetBlendMode] |
| [`SetDrawLayer`][SetDrawLayer] |
| [`SetPoint`][SetPoint] |
| [`SetSize`][SetSize] |
| [`SetTexCoord`][SetTexCoord] |
| [`SetTexture`][SetTexture] |
| [`SetVertexColor`][SetVertexColor] |

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Button Type | Global Name | Parent Key |
| :--- | :-- | :--- |
| Action | - | `SpellHighlightTexture` |
| Pet | - | `SpellHighlightTexture` |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Classic]: ../blob/main/Skins/Blizzard_Classic.lua
[Modern]: ../blob/main/Skins/Blizzard_Modern.lua

[Atlas_Classic]: https://github.com/Ketho/BlizzardInterfaceResources/blob/wrath/Resources/AtlasInfo.lua (Classic Atlas Info)
[Atlas_Retail]: https://github.com/Ketho/BlizzardInterfaceResources/blob/mainline/Resources/AtlasInfo.lua (Retail Atlas Info)

[ClearAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_ClearAllPoints (ClearAllPoints @ Wowpedia)
[SetAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_SetAllPoints (SetAllPoints @ Wowpedia)
[SetAtlas]: https://wowpedia.fandom.com/wiki/API_Texture_SetAtlas (SetAtlas @ Wowpedia)
[SetBlendMode]: https://wowpedia.fandom.com/wiki/UITYPE_AlphaMode (AlphaMode @ Wowpedia)
[SetDrawLayer]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetDrawLayer (SetDrawLayer @ Wowpedia)
[SetPoint]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetPoint (SetPoint @ Wowpedia)
[SetSize]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetSize (SetSize @ Wowpedia)
[SetTexCoord]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexCoord (SetTexCoord @ Wowpedia)
[SetTexture]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexture (SetTexture @ Wowpedia)
[SetVertexColor]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetVertexColor (SetVertexColor @ Wowpedia)
