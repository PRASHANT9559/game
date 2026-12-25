# 🐻 Bear

> **Category:** Predator / Land · **Zone:** Forest, Cave, Mountain · **Tier:** large

## Overview

Bear ek **Predator / Land** animal hai jo **Forest, Cave, Mountain** me milta hai.
Iska main ability **Strength / tank** hai. Har spawn par **friend ya foe**
(`is_friend`) decide hota hai — agar foe hai to player ki health down
hoti hai, agar friend hai to player ko benefit milta hai.

## Quick Stats

| Stat | Value |
|------|-------|
| Category | Predator / Land |
| Zone | Forest, Cave, Mountain |
| Tier | large |
| Rarity | Rare–Epic |
| Tameable | False |
| Default Friend? | False (aggressive) |
| Damage (foe) | 40–90 HP per swipe |
| Friend Benefit | Heavy armor material, strength buff |
| Level Range | 1–10,000 |

## Files (Deep Dive)

| File | Kya hai |
|------|---------|
| [workflow.md](workflow.md) | Spawn → friend/foe → outcome flow |
| [random_combination.md](random_combination.md) | Parts + combinations |
| [friend_or_foe.md](friend_or_foe.md) | `is_friend` logic, damage/benefit |
| [attack.md](attack.md) | Attack patterns + damage |
| [loot.md](loot.md) | Drops + crafting |
| [spawn.md](spawn.md) | Zone, level, rarity |
| [animation.md](animation.md) | Animations + SFX |

## Example Variants

| Variant | Details |
|---------|---------|
| Cave Bear | Black, 3.5m, 120 HP, territorial |
| Honey Bear | Brown, 2m, friendly after honey |
| Frost Bear | White, 3m, 100 HP, mountain |

## Related

- [../README.md](../README.md) — all animals
- [../friend-or-foe.md](../friend-or-foe.md) — global system
- [../damage-system.md](../damage-system.md) — health formula
