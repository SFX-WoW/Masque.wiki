<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `QuestBorder` region is the texture that identifies quest items.

<details open>
<summary><strong>Notes</strong></summary><p>

- This region is only available to **Item** buttons.

</p></details>

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :------ |
| [`Anchor`][SetPoint] | - |
| [`BlendMode`][SetBlendMode] | `BLEND` |
| [`Border`][SetTexture] | `Interface\ContainerFrame\UI-Icon-QuestBang`* |
| [`Color`][SetVertexColor] | `1, 1, 1, 1` |
| [`DrawLayer`][SetDrawLayer] | `OVERLAY` |
| [`DrawLevel`][SetDrawLayer] | `2` |
| [`Height`][SetSize] | `37` |
| [`OffsetX`][SetPoint] | `0` |
| [`OffsetY`][SetPoint] | `0` |
| [`Point`][SetPoint] | `CENTER` |
| [`RelPoint`][SetPoint] | `CENTER` |
| [`SetAllPoints`][SetAllPoints] | - |
| [`TexCoords`][SetTexCoord] | `0, 1, 0, 1` |
| [`Texture`][SetTexture] | `Interface\ContainerFrame\UI-Icon-QuestBorder`* |
| [`Width`][SetSize] | `36` |

<details open>
<summary><strong>Notes</strong></summary><p>

- These are the values used by **Masque** for **Item** buttons in the _Blizzard_ skins and may not reflect the default values of the base game.
- The `Border` attribute determines the texture used for an inactive quest item while the `Texture` attribute determines the texture used for an active quest item.

</p></details>

## [API Usage][Top]

### Methods

The following is a list of methods that may be used by **Masque** to apply skin settings to this region.

| Method |
| :----- |
| [`ClearAllPoints`][ClearAllPoints] |
| [`SetAllPoints`][SetAllPoints] |
| [`SetBlendMode`][SetBlendMode] |
| [`SetDrawLayer`][SetDrawLayer] |
| [`SetPoint`][SetPoint] |
| [`SetSize`][SetSize] |
| [`SetTexCoord`][SetTexCoord] |
| [`SetTexture`][SetTexture] |
| [`SetVertexColor`][SetVertexColor] |

### Hooks

The following is a list of related methods that Masque hooks along with descriptions of those hooks.

| Method | Types | Description |
| :----- | :---- | :---------- |
| [`SetTexture`][SetTexture] | Item | Allows Masque to update the texture. |

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Button Type | Global Name | Parent Key |
| :--- | :-- | :--- |
| Item | `IconQuestTexture` | - |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[ClearAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_ClearAllPoints (ClearAllPoints @ Wowpedia)
[SetAllPoints]: https://wowpedia.fandom.com/wiki/API_Region_SetAllPoints (SetAllPoints @ Wowpedia)
[SetBlendMode]: https://wowpedia.fandom.com/wiki/UITYPE_AlphaMode (AlphaMode @ Wowpedia)
[SetDrawLayer]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetDrawLayer (SetDrawLayer @ Wowpedia)
[SetPoint]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetPoint (SetPoint @ Wowpedia)
[SetSize]: https://wowpedia.fandom.com/wiki/API_ScriptRegionResizing_SetSize (SetSize @ Wowpedia)
[SetTexCoord]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexCoord (SetTexCoord @ Wowpedia)
[SetTexture]: https://wowpedia.fandom.com/wiki/API_Texture_SetTexture (SetTexture @ Wowpedia)
[SetVertexColor]: https://wowpedia.fandom.com/wiki/API_LayeredRegion_SetVertexColor (SetVertexColor @ Wowpedia)
