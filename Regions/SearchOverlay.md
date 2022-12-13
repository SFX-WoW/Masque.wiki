<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `SearchOverlay` region is the color or texture that appears over items that don't meet search criteria.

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
| [`Atlas`][SetAtlas] | - | - |
| [`BlendMode`][SetBlendMode] | `BLEND` | `BLEND` |
| [`Color`][SetVertexColor] | `0, 0, 0, 0.8` | `0, 0, 0, 0.8` |
| [`DrawLayer`][SetDrawLayer] | `OVERLAY` | `OVERLAY` |
| [`DrawLevel`][SetDrawLayer] | `4` | `4` |
| [`Height`][SetSize] | `36` | `37` |
| [`Mask`][Mask] | - | - |
| [`OffsetX`][SetPoint] | `0` | `0` |
| [`OffsetY`][SetPoint] | `0` | `0` |
| [`Point`][SetPoint] | `CENTER` | `CENTER` |
| [`RelPoint`][SetPoint] | `CENTER` | `CENTER` |
| [`SetAllPoints`][SetAllPoints] | `true` | - |
| [`TexCoords`][SetTexCoord] | `0, 1, 0, 1` | `0, 1, 0, 1` |
| [`Texture`][SetTexture] | - | - |
| [`UseAtlasSize`][SetAtlas] | - | - |
| `UseColor` | `true` | `true` |
| `UseMask` | - | `true` |
| [`Width`][SetSize] | `36` | `37` |

<details open>
<summary><strong>Notes</strong></summary><p>

- These are the values used by **Masque** for **Item** buttons in the respective _Blizzard_ skin and may not reflect the default values of the base game.
- The `UseColor` attribute tells **Masque** to use a [color texture][SetColorTexture] instead of a texture for the region.
- The `UseMask` attribute tells **Masque** to use the mask defined at the root level of the skin.

</p></details>

## [API Usage][Top]

### Methods

The following is a list of methods that may be used by **Masque** to apply skin settings to this region.

| Method |
| :--- |
| [`AddMaskTexture`][MaskTexture] |
| [`ClearAllPoints`][ClearAllPoints] |
| [`RemoveMaskTexture`][MaskTexture] |
| [`SetAllPoints`][SetAllPoints] |
| [`SetAtlas`][SetAtlas] |
| [`SetBlendMode`][SetBlendMode] |
| [`SetColorTexture`][SetColorTexture] |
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
| Item | `SearchOverlay` | `searchOverlay` |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Mask]: Mask (Regions / Mask)

[Classic]: ../blob/main/Skins/Blizzard_Classic.lua
[Modern]: ../blob/main/Skins/Blizzard_Modern.lua

[ClearAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_ClearAllPoints (ClearAllPoints @ Wowpedia)
[MaskTexture]: https://wowpedia.fandom.com/wiki/UIOBJECT_MaskTexture (MaskTexture @ Wowpedia)
[SetAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_SetAllPoints (SetAllPoints @ Wowpedia)
[SetAtlas]: https://wowpedia.fandom.com/wiki/API_Texture_SetAtlas (SetAtlas @ Wowpedia)
[SetBlendMode]: https://wowpedia.fandom.com/wiki/UITYPE_AlphaMode (AlphaMode @ Wowpedia)
[SetColorTexture]: https://wowpedia.fandom.com/wiki/API_Texture_SetColorTexture (SetColorTexture @ Wowpedia)
[SetDrawLayer]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetDrawLayer (SetDrawLayer @ Wowpedia)
[SetPoint]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetPoint (SetPoint @ Wowpedia)
[SetSize]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetSize (SetSize @ Wowpedia)
[SetTexCoord]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexCoord (SetTexCoord @ Wowpedia)
[SetTexture]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexture (SetTexture @ Wowpedia)
[SetVertexColor]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetVertexColor (SetVertexColor @ Wowpedia)
