# ImmortalBossAltar 0.4.5

## 0.4.5 changes
- Fixed End Crystal placement prevention by intercepting right-click interaction with obsidian/bedrock in End worlds. End crystals are entities, not blocks, so BlockPlaceEvent alone cannot detect their placement.

## 0.4.4 changes

- The final-hit reward is generated from the configured MythicMobs item (`EndDoomScoreSword`) and added to the killer's inventory.
- If the inventory has no room, the exact MythicMobs item is dropped naturally at the killer's location and the killer is notified.
- End Crystal placement is blocked throughout every End-dimension world until the permanent custom-boss defeat record is saved.
- After the custom boss is permanently defeated, End Crystal placement is allowed again so the vanilla Ender Dragon can be respawned.

## Manual altar coordinate setup

The altar does not guess cardinal pedestal coordinates. This avoids incorrect coordinates after End world regeneration or custom fountain layouts.

1. In the End, look at the central fountain's top support BEDROCK and run `/bossaltar setcenter`.
2. Look directly at the first intended pedestal BEDROCK and run `/bossaltar setpedestal 1`.
3. Repeat for the other three pedestals using `2`, `3`, and `4` in any order.
4. Run `/bossaltar status` and verify the four numbered coordinates before installing frames.

The number is a user-defined slot, not a compass direction. It is assigned to the exact BEDROCK block targeted by the player's crosshair.

## Offerings

- Place one Dragon Egg by right-clicking the central support BEDROCK while holding the egg.
- Place exactly one Glow Item Frame on each of the four manually configured pedestal blocks.
- Insert one Eye of Ender into each Glow Item Frame.
- Ordinary Item Frames do not count.
- The player who inserts the fourth and final Eye receives the clickable summon prompt.
- Only that same player can execute `/bossaltar summon`; other players are denied.
- The summon prompt is not broadcast to other players.

## Commands

- `/bossaltar setcenter`
- `/bossaltar setpedestal 1`
- `/bossaltar setpedestal 2`
- `/bossaltar setpedestal 3`
- `/bossaltar setpedestal 4`
- `/bossaltar status`
- `/bossaltar summon`
- `/bossaltar reset`
- `/bossaltar reload`

Run all setup commands while looking directly at the intended BEDROCK block. Use `/bossaltar status` to confirm saved coordinates.
