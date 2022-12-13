<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)

</p></details>

## [Overview][Top]

**Note:** _This page is a work in progress._

Masque supports a variety of button types. In order to for _Masque_ to process buttons efficiently, it's recommended to tell _Masque_ what type of button is being skinned. The following table list _Masque_'s internal types and their relative hierarchy.

| Type | Root Type(s) | Template(s) |
| --- | --- | --- |
| **`Action`** | `Action` | `ActionButtonTemplate` |
| `Pet` | `Action` | `ActionButtonTemplate`*, `PetActionButtonTemplate` |
| `Possess` | `Action` | `PossessButtonTemplate` |
| `Stance` | `Action` | `StanceButtonTemplate` |
| **`Item`** | `Item` | `ItemButtonTemplate`, `ContainerFrameItemButtonTemplate` |
| `Backpack` | `Item` | `BaseBagSlotButtonTemplate`* |
| `BagSlot` | `Item` | `BaseBagSlotButtonTemplate`* |
| `ReagentBag` | `Item`, `BagSlot` | `BaseBagSlotButtonTemplate`* |
| **`Aura`** | `Aura` | `AuraButtonTemplate` |
| `Buff` | `Aura` | `AuraButtonTemplate`, `BuffButtonTemplate` |
| `Debuff` | `Aura` | `AuraButtonTemplate`, `DebuffButtonTemplate` |
| `Enchant` | `Aura` | `AuraButtonTemplate`, `TempEnchantButtonTemplate` |

_* These vary between client versions._

[//]: # (Links)

[Top]: #Top (Top of the Page)
