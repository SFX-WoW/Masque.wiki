<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `SlotHighlight` region is the texture that appears when a bag slot is active.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to bag slot buttons in _Retail_.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | [Modern] |
| :--- | :--- |
| [`Anchor`][SetPoint] | - |
| [`Atlas`][SetAtlas] | [`bag-border-highlight`][Atlas_Retail] |
| [`BlendMode`][SetBlendMode] | `BLEND` |
| [`Color`][SetVertexColor] | `1, 1, 1, 1` |
| [`DrawLayer`][SetDrawLayer] | `ARTWORK` |
| [`DrawLevel`][SetDrawLayer] | `0` |
| [`Height`][SetSize] | `36` |
| [`OffsetX`][SetPoint] | `0` |
| [`OffsetY`][SetPoint] | `0` |
| [`Point`][SetPoint] | `CENTER` |
| [`RelPoint`][SetPoint] | `CENTER` |
| [`SetAllPoints`][SetAllPoints] | `true` |
| [`TexCoords`][SetTexCoord] | `0, 1, 0, 1` |
| [`Texture`][SetTexture] | - |
| [`UseAtlasSize`][SetAtlas] | `false` |
| [`Width`][SetSize] | `36` |

<details open>
<summary><strong>Notes</strong></summary><p>

- These are the values used by **Masque** for bag slot buttons in the _[Blizzard Modern][Modern]_ skin and may not reflect the default values of the base game or other slot types.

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
| Item | - | `SlotHighlightTexture` |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Mask]: Mask (Regions / Mask)

[Modern]: ../blob/main/Skins/Blizzard_Modern.lua (Blizzard Modern Skin)

[Atlas_Retail]: https://github.com/Ketho/BlizzardInterfaceResources/blob/mainline/Resources/AtlasInfo.lua (Retail Atlas Info)

[ClearAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_ClearAllPoints (ClearAllPoints @ Wowpedia)
[SetAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_SetAllPoints
[SetAtlas]: https://wowpedia.fandom.com/wiki/API_Texture_SetAtlas (SetAtlas @ Wowpedia)
[SetBlendMode]: https://wowpedia.fandom.com/wiki/UITYPE_AlphaMode (AlphaMode @ Wowpedia)
[SetDrawLayer]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetDrawLayer (SetDrawLayer @ Wowpedia)
[SetPoint]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetPoint (SetPoint @ Wowpedia)
[SetSize]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetSize (SetSize @ Wowpedia)
[SetTexCoord]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexCoord (SetTexCoord @ Wowpedia)
[SetTexture]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexture (SetTexture @ Wowpedia)
[SetVertexColor]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetVertexColor (SetVertexColor @ Wowpedia)
