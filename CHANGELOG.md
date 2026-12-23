# Changelog

## 1.2.1 — 2026-12-23

### Changed

- Replaced the manhunt horde with: 1 boss zombie (100 health, 6 attack damage, visible name), 4 normal zombies, 3 skeletons wearing iron helmets, and 3 spiders.

## 1.2.0 — 2026-12-23

### Added

- Track successful armor thefts per player. The third successful theft triggers a monster manhunt:
  - Spawns a horde of 3 zombies, 2 skeletons and 1 spider around the thief, and pulls nearby hostile mobs onto them.
  - Applies Slowness II, Weakness II and Poison II for 20 seconds, refreshed every second.
  - Kills the thief after 10 seconds with a scripted death.
- Death now clears the curse, theft count and any pending manhunt. Cursed state still persists across logout and server restarts.

### Changed

- The curse no longer survives death; respawn syncs the cleared state to the client.
- `/cobblestone_armor curse clear [players]` now also clears the theft count, pending manhunt and the retribution effects.

## 1.1.1 — 2026-12-20

### Changed

- Increased the cursed player's lightning strike chance from 0.5% to **2% per second** in ordinary rain, and from 1% to **5% per second** during thunderstorms.

## 1.1.0 — 2026-12-20

### Added

- Permanent **Cobblestone Curse** after the first successful armor theft.
  - Cursed players have a chance to be struck by lightning while standing in rain (0.5% per second in rain, 1% during thunderstorms).
  - Trades with villagers, wandering traders, and other vanilla merchant menus cost 100x for both cost A and cost B.
  - The curse persists across death, logout, and server restarts, and is synced to the client so prices match on both sides.
- Payment slots can temporarily hold oversized stacks (>64), and cursed-price payments are collected from multiple matching inventory stacks.
- Admin command `/cobblestone_armor curse clear [players]` (permission level 2) to remove the curse from online players.

### Notes

- The curse is per-player and does not stack if the player steals again.
- The 100x price is applied after vanilla price modifiers; free trades remain free.
- If the total 100x cost cannot fit in the player's inventory, the trade cannot be completed.

## 1.0.0 — 2026-12-20

### Added

- Cobblestone Helmet, Chestplate, Leggings, and Boots with lower armor and durability than chainmail.
- Crafting recipes using only cobblestone.
- Armor theft: right-click another player while holding a matching cobblestone armor piece to steal their armor in that slot. The stolen armor keeps its item data but only one third of its remaining durability is left.
- Armor tooltips, language files (Chinese and English), item models, armor layer textures, and a generated preview image.
