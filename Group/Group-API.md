<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><br />

- [Overview](#overview)
- [Methods](#methods)

</details>

## [Overview][Top]

Masque's Group API provides authors with the means to interact with Masque's skinning engine at the group level. Using a group's meta-methods, authors can add or remove groups and buttons, retrieve skin settings, or refresh a group or button's skin in the event of a conflict.

### Button Group

A button group is a collection of buttons that are part of a common frame, object or add-on. These groups allow Masque to organize the buttons logically and to display them in a user-friendly way in Masque's interface. The following example demonstrates the group hierarchy.

#### Example

```txt
- AddOn
   - Bar1
      - Bar1Button1
      - Bar1Button2
      - Bar1Button3
   - Bar2
      - Bar2Button1
      - Bar2Button2
      ...
```

> [!NOTE]
> While the add-on group and its sub-groups can each have their own buttons, only the add-on group can have sub-groups. This limitation is intentional to prevent excessive nesting.

### Getting Started

In order to access the methods for a group, one first needs to establish a reference to [Masque's API](Masque-API "Masque API Reference"). Once established, the author can then create a new group or retrieve a reference to an existing group by calling the [`Group`](Group "Masque / Group()") API method.

#### Example

```lua
-- Establish a reference to Masque.
local Masque, MSQ_Version = LibStub("Masque", true)

if Masque then
   -- Retrieve a reference to a new or existing group.
   local myGroup = Masque:Group("myAddon", "myBar1")
end
```

## [Methods][Top]

The following table lists the methods available to the Group API along with descriptions of their purpose. For more information about a particular method's usage, visit its page by clicking the relevant link.

### Method List

| Method | Description |
| :----- | :---------- |
| [`AddButton`](AddButton "Group:AddButton()") | Adds a button to the calling group and applies its skin. |
| [`Delete`](Delete "Group:Delete()") | Removes the calling group and any sub-groups or buttons. |
| [`GetColor`](GetColor "Group:GetColor()") | Returns a set of color values assigned to a region. |
| [`GetLayer`](GetLayer "Group:GetLayer()") | Returns the requested region for the specified button. |
| [`GetOptions`](GetOptions "Group:GetOptions()") | Returns an [AceConfig-3.0] options table for a group. |
| [`RemoveButton`](RemoveButton "Group:RemoveButton()") | Removes a button from the calling group and applies a default skin. |
| [`RegisterCallback`](RegisterCallback "Group:RegisterCallback()") | Registers a callback at the group level. |
| [`ReSkin`](ReSkin "Group:ReSkin()") | Reapplies the current skin to a group's button(s). |
| [`SetFrameSize`](SetFrameSize "Group:SetFrameSize()") | Sets the internal size of a group's button(s). |
| [`SetName`](SetName "Group:SetName()") | Changes the name of the calling group and updates **Masque**'s GUI. |

### Deprecated Methods

- `SetCallback` - Use [`RegisterCallback`](RegisterCallback "Group:RegisterCallback()").

[//]: # (Links)

[Top]: #Top (Top of the Page)

[AceConfig-3.0]: https://www.wowace.com/projects/ace3 (Ace3 @ WoW Ace)
