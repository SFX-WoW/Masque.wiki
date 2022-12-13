<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `SlotIcon` region is a custom texture that serves as a replacement for the `Icon` region that was removed from the `Backpack` in _Dragonflight_.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to the `Backpack` button type in _Retail_.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :-----: |
| [`Anchor`][SetPoint] | - | - |
| [`BlendMode`](Attributes#BlendMode "Attributes / BlendMode") | `BLEND` |
| [`Color`](Attributes#Color "Attributes / Color") | `1, 1, 1, 1` |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `ARTWORK` |
| [`DrawLevel`](Attributes#DrawLevel "Attributes / DrawLevel") | `-1` |
| [`Height`](Attributes#Height "Attributes / Height") | `36` |
| [`Hide`](Attributes#Hide "Attributes / Hide") | `true` |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0` |
| [`Mask`](Mask "Regions / Mask") | - |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `false` |
| [`TexCoords`](Attributes#TexCoords "Attributes / TexCoords") | `0, 1, 0, 1` |
| [`Texture`](Attributes#Texture "Attributes / Texture") | `nil` |
| [`Width`](Attributes#Width "Attributes / Width") | `36` |

<details open>
<summary><strong>Notes</strong></summary><p>

- These are the values used by **Masque** for the **Backpack** button in the _[Blizzard Modern][Modern]_ skin and may not reflect the default values of the base game.

</p></details>

## [API Usage][Top]

### Methods

The following is a list of methods that are used by Masque to apply skin settings to this region.

| Method |
| :----- |
| [`AddMaskTexture`][MaskTexture] |
| [`ClearAllPoints`][ClearAllPoints] |
| [`Hide`][Hide] |
| [`RemoveMaskTexture`][MaskTexture] |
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

Due to the custom nature of this region, use Masque's [`GetSlotIcon`](GetSlotIcon "API / GetSlotIcon") API method to gain access to it.

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Modern]: ../blob/main/Skins/Blizzard_Modern.lua (Blizzard Modern Skin)

[ClearAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_ClearAllPoints (ClearAllPoints @ Wowpedia)
[Hide]: https://wowpedia.fandom.com/wiki/API_ScriptRegion_Hide (Hide @ Wowpedia)
[MaskTexture]: https://wowpedia.fandom.com/wiki/UIOBJECT_MaskTexture (MaskTexture @ Wowpedia)
[SetAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_SetAllPoints (SetAllPoints @ Wowpedia)
[SetAtlas]: https://wowpedia.fandom.com/wiki/API_Texture_SetAtlas (SetAtlas @ Wowpedia)
[SetBlendMode]: https://wowpedia.fandom.com/wiki/UITYPE_AlphaMode (AlphaMode @ Wowpedia)
[SetColorTexture]: https://wowpedia.fandom.com/wiki/API_Texture_SetColorTexture (SetColorTexture @ Wowpedia)
[SetDrawLayer]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetDrawLayer (SetDrawLayer @ Wowpedia)
[SetParent]: https://wowpedia.fandom.com/wiki/API_ScriptRegion_SetParent (SetParent @ Wowpedia)
[SetPoint]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetPoint (SetPoint @ Wowpedia)
[SetSize]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetSize (SetSize @ Wowpedia)
[SetTexCoord]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexCoord (SetTexCoord @ Wowpedia)
[SetTexture]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexture (SetTexture @ Wowpedia)
[SetVertexColor]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetVertexColor (SetVertexColor @ Wowpedia)
[Show]: https://wowpedia.fandom.com/wiki/API_ScriptRegion_Show (Show @ Wowpedia)
