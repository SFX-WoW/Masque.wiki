<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `Pushed` region is the texture that appears when a button is pushed.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to **Action** and **Item** buttons and their derivatives.
- If [button states][Normal] are enabled, this region is shown and the [`Normal`][Normal] region is hidden whenever the button is pressed.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | [Classic] | [Modern] |
| :--- | :--- | :--- |
| [`Anchor`][SetPoint] | - | - |
| [`Atlas`][SetAtlas] | - | [`UI-HUD-ActionBar-IconFrame-Down`][Atlas_Retail] |
| [`BlendMode`][SetBlendMode] | `BLEND` | `BLEND` |
| [`Color`][SetVertexColor] | `1, 1, 1, 1` | `1, 1, 1, 1` |
| [`DrawLayer`][SetDrawLayer] | `ARTWORK` | `ARTWORK` |
| [`DrawLevel`][SetDrawLayer] | `0` | `0` |
| [`Height`][SetSize] | `38` | `36` |
| [`Mask`][Mask] | - | - |
| [`OffsetX`][SetPoint] | `0` | `0` |
| [`OffsetY`][SetPoint] | `0` | `0` |
| [`Point`][SetPoint] | `CENTER` | `CENTER` |
| [`RelPoint`][SetPoint] | `CENTER` | `CENTER` |
| [`SetAllPoints`][SetAllPoints] | - | - |
| [`TexCoords`][SetTexCoord] | `0, 1, 0, 1` | `0, 1, 0, 1` |
| [`Texture`][SetTexture] | `Interface\Buttons\UI-Quickslot-Depress` | - |
| [`UseAtlasSize`][SetAtlas] | - | `false` |
| `UseColor` | - | - |
| `UseMask` | - | - |
| [`Width`][SetSize] | `38` | `37` |

<details open>
<summary><strong>Notes</strong></summary><p>

- These are the values used by **Masque** for **Action** buttons in the respective _Blizzard_ skin and may not reflect the default values of the base game or other button types.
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

| Button Type | Global Name | Parent Key | Parent Method |
| :--- | :--- | :--- | :--- |
| Action | - | - | [`GetPushedTexture`][Widget_API] |
| Item | - | - | [`GetPushedTexture`][Widget_API] |
| Pet | - | - | [`GetPushedTexture`][Widget_API] |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Mask]: Mask (Regions / Mask)
[Normal]: Normal (Regions / Normal)

[Classic]: ../blob/main/Skins/Blizzard_Classic.lua (Blizzard Classic Skin)
[Modern]: ../blob/main/Skins/Blizzard_Modern.lua (Blizzard Modern Skin)

[Atlas_Retail]: https://github.com/Ketho/BlizzardInterfaceResources/blob/mainline/Resources/AtlasInfo.lua (Retail Atlas Info)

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
[Widget_API]: https://wowpedia.fandom.com/wiki/Widget_API (Widget API @ Wowpedia)
