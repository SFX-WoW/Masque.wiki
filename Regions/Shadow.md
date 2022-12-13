<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `Shadow` region is a custom region that adds a glow or shadow effect to a button.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is hidden on empty buttons.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :--- | :--- |
| [`Anchor`][SetPoint] | - | - |
| [`Atlas`][SetAtlas] | - |
| [`BlendMode`][SetBlendMode] | `BLEND` |
| [`Color`][SetVertexColor] | `1, 1, 1, 1` |
| [`DrawLayer`][SetDrawLayer] | `ARTWORK` |
| [`DrawLevel`][SetDrawLayer] | `-1` |
| [`Height`][SetSize] | `36` |
| [`Hide`][Hide] | `true` |
| [`OffsetX`][SetPoint] | `0` |
| [`OffsetY`][SetPoint] | `0` |
| [`Point`][SetPoint] | `CENTER` |
| [`RelPoint`][SetPoint] | `CENTER` |
| [`SetAllPoints`][SetAllPoints] | - |
| [`TexCoords`][SetTexCoord] | `0, 1, 0, 1` |
| [`Texture`][SetTexture] | - |
| [`UseAtlasSize`][SetAtlas] | - |
| [`Width`][SetSize] | `36` |

## [API Usage][Top]

### Methods

The following is a list of methods that may be used by **Masque** to apply skin settings to this region.

| Method |
| :----- |
| [`ClearAllPoints`][ClearAllPoints] |
| [`Hide`][Hide] |
| [`SetAllPoints`][SetAllPoints] |
| [`SetAtlas`][SetAtlas] |
| [`SetBlendMode`][SetBlendMode] |
| [`SetDrawLayer`][SetDrawLayer] |
| [`SetParent`][SetParent] |
| [`SetPoint`][SetPoint] |
| [`SetSize`][SetSize] |
| [`SetTexCoord`][SetTexCoord] |
| [`SetTexture`][SetTexture] |
| [`SetVertexColor`][SetVertexColor] |
| [`Show`][Show] |

### Region Access

Due to the custom nature of this region, use Masque's [`GetShadow`](GetShadow "API / GetShadow") API method to gain access to it.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[ClearAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_ClearAllPoints (ClearAllPoints @ Wowpedia)
[Hide]: https://wowpedia.fandom.com/wiki/API_ScriptRegion_Hide (Hide @ Wowpedia)
[SetAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_SetAllPoints (SetAllPoints @ Wowpedia)
[SetAtlas]: https://wowpedia.fandom.com/wiki/API_Texture_SetAtlas (SetAtlas @ Wowpedia)
[SetBlendMode]: https://wowpedia.fandom.com/wiki/UITYPE_AlphaMode (AlphaMode @ Wowpedia)
[SetDrawLayer]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetDrawLayer (SetDrawLayer @ Wowpedia)
[SetParent]: https://wowpedia.fandom.com/wiki/API_ScriptRegion_SetParent (SetParent @ Wowpedia)
[SetPoint]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetPoint (SetPoint @ Wowpedia)
[SetSize]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetSize (SetSize @ Wowpedia)
[SetTexCoord]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexCoord (SetTexCoord @ Wowpedia)
[SetTexture]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexture (SetTexture @ Wowpedia)
[SetVertexColor]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetVertexColor (SetVertexColor @ Wowpedia)
[Show]: https://wowpedia.fandom.com/wiki/API_ScriptRegion_Show (Show @ Wowpedia)
