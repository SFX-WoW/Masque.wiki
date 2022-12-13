<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Action Buttons](#action-buttons)
- [Aura Buttons](#aura-buttons)
- [Item Buttons](#item-buttons)

</p></details>

## [Overview][Top]

The following tables list the regions that Masque may modify during the skinning process. Note that some regions are only available for certain button types and are listed accordingly.

### Common Regions

The regions listed below are available to all button types.

| Region | Type | Description |
| :----- | :--: | :---------- |
| [Backdrop](Backdrop "Regions / Backdrop") | Texture | A custom texture that appears behind all other regions. |
| [Cooldown](Cooldown "Regions / Cooldown") | Frame | The frame that indicates the remaining cooldown of an ability or item. |
| [Count](Count "Regions / Count") | FontString | The text that indicates the remaining charges of an ability or item. |
| [Gloss](Gloss "Regions / Gloss") | Texture | A custom texture that provides a gloss or shine effect. |
| [Icon](Icon "Regions / Icon") | Texture | The texture indicating the ability or item assigned to a button. |
| [Mask](Mask "Regions / Mask") | Texture | A custom texture used to mask other regions. |
| [Normal](Normal "Regions / Normal") | Texture | The artwork that covers the edges of an icon. |
| [Shadow](Shadow "Regions / Shadow") | Texture | A custom texture that provides a shadow or glow effect. |

## [Action Buttons][Top]

### Action

In addition to the [common regions](#common-regions), **Action** buttons have access to the regions listed below.

| Region | Type | Description |
| :----- | :--: | :---------- |
| [AutoCastable](AutoCastable "Regions / AutoCastable") | Texture | The texture that appears over abilities that can be auto-cast. |
| [Border](Border "Regions / Border") | Texture | The border texture that appears on equipped items. |
| [ChargeCooldown](ChargeCooldown "Regions / ChargeCooldown") | Frame | The frame that indicates the remaining charge cooldown of an ability. |
| [Checked](Checked "Regions / Checked") | Texture | The texture that appears when a toggled ability is enabled. |
| [Flash](Flash "Regions / Flash") | Texture | The texture that flashes when auto-attack is enabled. |
| [Highlight](Highlight "Regions / Highlight") | Texture | The texture that appears when hovering over an ability. |
| [HotKey](HotKey "Regions / HotKey") | FontString | The text that indicates the key binding of a button. |
| [Name](Name "Regions / Name") | FontString | The text that displays the macro name of a button. |
| [NewAction](NewAction "Regions / NewAction") | Texture | The texture that appears on newly-added abilities on an action bar. |
| [Pushed](Pushed "Regions / Pushed") | Texture | The texture that appears when a button is pressed. |
| [SpellHighlight](SpellHighlight "Regions / SpellHighlight") | Texture | The texture that flashes on an ability when its spell book entry is hovered over. |

### Pet

**Pet** action buttons have access to all [Action](#action) button regions in addition to those listed below.

| Region | Type | Description |
| :----- | :--: | :---------- |
| [AutoCastShine](AutoCastShine "Regions / AutoCastShine") | Frame | The animation frame when a pet action's auto-cast ability is enabled. |

## [Aura Buttons][Top]

### Aura, Debuff & Enchant

In addition to the [common regions](#common-regions), **Aura**, **Debuff** and **Enchant** buttons have access to the regions listed below.

| Region | Type | Description |
| :----- | :--: | :---------- |
| [Border](Border "Regions / Border") | Texture | The border texture that appears on harmful effect icons. |
| [Duration](Duration "Regions / Duration") | FontString | The text that displays the remaining time of an aura. |

## [Item Buttons][Top]

### Item

In addition to the [common regions](#common-regions), **Item** buttons have access to the regions listed below.

| Region | Type | Description |
| :----- | :--: | :---------- |
| [ContextOverlay](ContextOverlay "Regions / ContextOverlay") | Texture | The overlay that appears over non-contextual items. |
| [Highlight](Highlight "Regions / Highlight") | Texture | The texture that appears when hovering over an item. |
| [IconBorder](IconBorder "Regions / IconBorder") | Texture | The border texture that indicates item quality. |
| [IconOverlay](IconOverlay "Regions / IconOverlay") | Texture | The texture that appears on Azerite items. |
| [IconOverlay2](IconOverlay2 "Regions / IconOverlay2") | Texture | The texture that appears on Conduit items. |
| [JunkIcon](JunkIcon "Regions / JunkIcon") | Texture | The icon that appears on poor-quality items. |
| [NewItem](NewItem "Regions / NewItem") | Texture | The texture that appears on newly-acquired items. |
| [Pushed](Pushed "Regions / Pushed") | Texture | The texture that appears when a button is pressed. |
| [QuestBorder](QuestBorder "Regions / QuestBorder") | Texture | The border texture that appears on quest items. |
| [SearchOverlay](SearchOverlay "Regions / SearchOverlay") | Texture | The overlay that appears over items that don't match search criteria. |
| [SlotHighlight](SlotHighlight "Regions / SlotHighlight") | Texture | The texture that appears on open bags. |
| [UpgradeIcon](UpgradeIcon "Regions / UpgradeIcon") | Texture | The icon that appears on items that are an upgrade. |

### BackPack

In addition to the [item regions](#item), the **BackPack** button has access to the regions listed below.

| Region | Type | Description |
| :----- | :--: | :---------- |
| [SlotIcon](SlotIcon "Regions / SlotIcon") | Texture | A replacement icon for _Dragonflight_ bag slot buttons. |

[//]: # (Links)

[Top]: #Top (Top of the Page)
