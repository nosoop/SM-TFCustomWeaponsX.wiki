## Natives

- `CWX_IsItemUIDValid` checks if the given item UID is valid.
- `CWX_SetPlayerLoadoutItem` adds the item with the given UID to the player's inventory.
  - If `LOADOUT_FLAG_UPDATE_BACKEND` is *not* present, the loadout item is applied temporarily &mdash; it will not replace any item the player has selected themselves.
- `CWX_EquipPlayerItem` immediately spawns and equips the given item UID.
- `CWX_GetItemUIDFromEntity` returns the custom item UID attached to an weapon / wearable, if one exists.  (It does not check the UID for validity.)
- `CWX_GetItemExtData` returns the extended data subsection for a custom item definition by name, if one exists.  (You do not have to check the UID for validity.)

ℹ️ TODO: Add functionality to clear loadout items, and to temporarily unset custom items via native.