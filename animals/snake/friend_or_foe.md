# Snake — Friend or Foe?

## The Boolean

Har spawned Snake ke paas ek `is_friend` flag hota hai:

```
is_friend = false  →  Foe (attack / threat)
is_friend = true   →  Friend (help / resource)
```

Default spawn: **False (aggressive spawn)**

## If `is_friend = false` (Foe)

| Cheez | Value |
|-------|-------|
| Damage per hit | 8–45 HP per bite |
| Attack cooldown | 2.0 sec |
| Poison chance | 30–60% |
| Player health down | `Damage × Size_Scale` |
| Counter | Flashlight, antidote, shield |

**Player ko kya karna chahiye:**
- Dodge/block karo.
- Flashlight, antidote, shield use karo.
- Health low ho to retreat.

## If `is_friend = true` (Friend)

| Benefit | Value |
|---------|-------|
| Night Guide | Night guide, venom antidote, rare fruit tracking |
| Trust reward | Snake DNA → venom / stealth upgrade |
| Companion? | True/False |

**Friend kaise banayein:**
1. Feed fruit 3x ya trap se rescue karo
2. 3 successful interactions
3. Trust meter 100% → friend

## State Machine

```mermaid
stateDiagram-v2
    [*] --> Hostile
    Hostile --> Neutral: Player avoids / feeds
    Neutral --> Friendly: Trust 100%
    Friendly --> Hostile: Player attacks
    Neutral --> Hostile: Player attacks
```

## Code

```cpp
if (animal.is_friend) {
    // No damage — benefit do
    animal.giveBenefit(player);   // Night Guide
} else {
    player.health -= animal.damage * animal.sizeScale;
    animal.applyStatus(player);   // Venom / stealth
}
```

## Related

- [../friend-or-foe.md](../friend-or-foe.md)
- [../damage-system.md](../damage-system.md)
- [attack.md](attack.md)
