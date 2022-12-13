<a name="Top"></a>
<details open>
<summary><strong>Contents</strong></summary><p>

- [Overview](#overview)
- [Reference](#reference)

</p></details>

## [Overview][Top]

The `Delete` method of the [Group API] removes the calling group and any child groups and buttons from Masque.

#### Example

```lua
MSQ_Group:Delete()
```

<details open>
<summary><strong>Notes</strong></summary><p>

- If the group is enabled, the default skin of the add-on will be applied prior to the removal of the group, if one is supplied. If no add-on skin is available, the default skin will be applied.
- The deletion of the group is permanent, so this method should only be called if the group will no longer be eligible to be skinned by Masque.

</p></details>

## [Reference][Top]

### Signature

```lua
{Group}:Delete()
```

[//]: # (Links)

[Top]: #Top (Top of the Page)

[Group API]: Group-API (Group API Reference)
