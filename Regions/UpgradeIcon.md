<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `UpgradeIcon` region is the texture that indicates if an item is an upgrade.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to **Item** buttons.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | [Classic] | [Modern] |
| :--- | :--- | :--- |
| [`Anchor`][SetPoint] | - | - |
| [`Atlas`][SetAtlas] | [`bags-greenarrow`][Atlas_Classic] | [`bags-greenarrow`][Atlas_Retail] |
| [`BlendMode`][SetBlendMode] | `BLEND` | `BLEND` |
| [`Color`][SetVertexColor] | `1, 1, 1, 1` | `1, 1, 1, 1` |
| [`DrawLayer`][SetDrawLayer] | `OVERLAY` | `OVERLAY` |
| [`DrawLevel`][SetDrawLayer] | `1` | `1` |
| [`Height`][SetSize] | `22` | `22` |
| [`OffsetX`][SetPoint] | `0` | `0` |
| [`OffsetY`][SetPoint] | `0` | `0` |
| [`Point`][SetPoint] | `TOPLEFT` | `TOPLEFT` |
| [`RelPoint`][SetPoint] | `TOPLEFT` | `TOPLEFT` |
| [`SetAllPoints`][SetAllPoints] | - | - |
| [`TexCoords`][SetTexCoord] | `0, 1, 0, 1` | `0, 1, 0, 1` |
| [`Texture`][SetTexture] | - | - |
| [`UseAtlasSize`][SetAtlas] | `true` | `true` |
| [`Width`][SetSize] | `20` | `20` |

<details open>
<summary><strong>Notes</strong></summary><p>

- These are the values used by **Masque** for **Item** buttons in the respective _Blizzard_ skin and may not correspond with the default values of the base game.

</p></details>

## [API Usage][Top]

### Methods

The following is a list of methods that may be used by Masque to apply skin settings to this region.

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
| :--- | :--- | :--- |
| Item | - | `UpgradeIcon` |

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
