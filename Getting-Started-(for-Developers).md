## Natives

- `CWX_IsItemUIDValid` checks if the given item UID is valid.
- `CWX_SetPlayerLoadoutItem` adds the item with the given UID to the player's inventory.
  - If `LOADOUT_FLAG_UPDATE_BACKEND` is *not* present, the loadout item is applied temporarily &mdash; it will not replace any item the player has selected themselves.
- `CWX_EquipPlayerItem` immediately spawns and equips the given item UID.
- `CWX_GetItemUIDFromEntity` returns the custom item UID attached to an weapon / wearable, if one exists.  (It does not check the UID for validity.)
- `CWX_GetItemExtData` returns the extended data subsection for a custom item definition by name, if one exists.  (You do not have to check the UID for validity.)
  - For an example, [see its usage in CW3toX](https://github.com/nosoop/SM-TFCW3toX/blob/c929e7338d2889d503d12d94dfc79fa633a28f59/scripting/cw3toX.sp#L128-L148).

ℹ️ TODO: Add functionality to clear loadout items, and to temporarily unset custom items via native.

## Item information: CWX module vs attribute

If it needs to be tied to a custom item definition and can't be used outside of CWX, it should be a module.  Examples include:

- Item descriptions
- Defining resources to precache / mark for download

Otherwise, writing something as an attribute provides far greater flexibility.
