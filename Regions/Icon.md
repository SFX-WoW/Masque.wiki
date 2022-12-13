<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Skin Settings](#skin-settings)
- [API Usage](#api-usage)

</p></details>

## [Overview][Top]

The `Icon` region is the texture that displays the ability, item or spell assigned to a button.

## [Skin Settings][Top]

### Attributes

The following is a list of attributes available to this region and their default values.

| Attribute | Default |
| :-------- | :-----: |
| [`DrawLayer`](Attributes#DrawLayer "Attributes / DrawLayer") | `BACKGROUND` |
| [`DrawLevel`](Attributes#DrawLevel "Attributes / DrawLevel") | `0` |
| [`Height`](Attributes#Height "Attributes / Height") | `36` |
| [`Mask`](Mask "Regions / Mask") | - |
| [`OffsetX`](Attributes#OffsetX "Attributes / OffsetX") | `0` |
| [`OffsetY`](Attributes#OffsetY "Attributes / OffsetY") | `0` |
| [`Point`](Attributes#Point "Attributes / Point") | `CENTER` |
| [`RelPoint`](Attributes#RelPoint "Attributes / RelPoint") | `CENTER` |
| [`SetAllPoints`](Attributes#SetAllPoints "Attributes / SetAllPoints") | `false` |
| [`TexCoords`](Attributes#TexCoords "Attributes / TexCoords") | `0, 1, 0, 1` |
| [`Width`](Attributes#Width "Attributes / Width") | `36` |

<details open>
<summary><strong>Notes</strong></summary><p>

- Skins cannot modify the texture or color of this region, as these features are controlled by the game and/or add-on.

</p></details>

## [API Usage][Top]

This region must always be passed to Masque through the `Regions` table, even if it has no texture assigned to it, as the region can still be skinned without it.

### Methods

The following is a list of methods that are used by Masque to apply skin settings to this region.

| Method |
| :----- |
| `AddMaskTexture` |
| `ClearAllPoints` |
| `RemoveMaskTexture` |
| `SetDrawLayer` |
| `SetParent` |
| `SetPoint` |
| `SetSize` |
| `SetTexCoord` |

### Hooks

The following is a list of related methods that Masque hooks along with descriptions of those hooks.

| Method | Types | Description |
| :----- | :---: | :---------- |
| Hide | Action, Item, Pet | Hides the `Gloss` and `Shadow` regions. Updates the `Normal` region. |
| Show | Action, Item, Pet | Shows the `Gloss` and `Shadow` regions. Updates the `Normal` region. |

### Definitions

The following is a list of region definitions for each applicable button type if the button is derived from a template of that type.

| Type | Key | Name |
| :--- | :-: | :--: |
| Action | `icon` | `Icon` |
| Aura/Buff | `Icon`\* | `Icon` |
| Debuff | `Icon`\* | `Icon` |
| Enchant | `Icon`\* | `Icon` |
| Item | `icon` | `IconTexture` |

\* _Retail only._

[//]: # (Links)

[Top]: #Top (Top of the Page)
