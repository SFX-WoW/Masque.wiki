<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><br />

- [Overview](#overview)
- [Methods](#methods)

</details>

## [Overview][Top]

Masque's API is a library-style interface that provides authors with access to the [Group API] and other utility methods for interacting with Masque.

### Getting Started

In order to access Masque's API, one must first get a reference to the API via [LibStub], as shown below.  Note that the [LibStub] call also returns the latest [`API_VERSION`](API_VERSION "API_VERSION"), in the event that an author needs to target a specific version of Masque.

#### Example

```lua
-- Establish a reference to Masque.
local Masque, MSQ_Version = LibStub("Masque", true)

-- Target a specific version.
if Masque and MSQ_Version >= 100002 then
  -- Do stuff.
end
```

## [Methods][Top]

The following tables list the methods available to Masque's API along with descriptions of their purpose. For more detailed information about a particular method's usage, visit its reference page by clicking the relevant link.

### Group Methods

| Method | Description |
| :----- | :---------- |
| [`GetGroupByID`](GetGroupByID "Masque:GetGroupByID()") | Returns a specific group object and provides access to the [Group API]. |
| [`Group`](Group "Masque:Group()") | Creates and/or returns a group object that provides access to the [Group API]. |

### Skin Methods

| Method | Description |
| :----- | :---------- |
| [`AddSkin`](AddSkin "Masque:AddSkin()") | Adds skin data to Masque. |
| [`GetDefaultSkin`](GetDefaultSkin "Masque:GetDefaultSkin()") | Returns the name and table of the default skin. |
| [`GetSkin`](GetSkin "Masque:GetSkin()") | Returns skin data for the specified skin. |
| [`GetSkins`](GetSkins "Masque:GetSkins()") | Returns a table of all skin data. |

### Utility Methods

| Method | Description |
| :----- | :---------- |
| [`AddSpellAlert`](AddSpellAlert "Masque:AddSpellAlert()") | Adds a custom spell alert to Masque. |
| [`AddType`](AddType "Masque:AddType()") | Adds a custom button type to Masque. |
| [`GetBackdrop`](GetBackdrop "Masque:GetBackdrop()") | Returns the `Backdrop` region of a button. |
| [`GetGloss`](GetGloss "Masque:GetGloss()") | Returns the `Gloss` region of a button. |
| [`GetNormal`](GetNormal "Masque:GetNormal()") | Returns the `Normal` region of a button. |
| [`GetShadow`](GetShadow "Masque:GetShadow()") | Returns the `Shadow` region of a button. |
| [`GetSlotIcon`](GetSlotIcon "Masque:GetSlotIcon()") | Returns the `SlotIcon` region of a button. |
| [`GetSpellAlert`](GetSpellAlert "Masque:GetSpellAlert()") | Returns the spell alert textures assigned to a shape. |
| [`Register`](Register "Masque:Register()") | Registers a callback with Masque. |
| [`SetEmpty`](SetEmpty "Masque:SetEmpty()") | Sets the empty state of a button. |
| [`UpdateCharge`](UpdateCharge "Masque:UpdateCharge()") | Updates the `ChargeCooldown` of a button. |
| [`UpdateSpellAlert`](UpdateSpellAlert "Masque:UpdateSpellAlert()") | Updates the `SpellAlert` for a button. |

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)

[LibStub]: https://www.wowace.com/projects/libstub (LibStub @ WoW Ace)
