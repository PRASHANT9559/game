# Varkhan ki strategy • UE5 Blueprint plan

Demo mein sirf reveal hai. Baad ke combat prototype mein Behavior Tree aur Blackboard use karo.

Har completed fight ke liye FightID, Result, Weapon, LeftHits, RightHits, FrontHits aur Form save karo. Side boss ki facing ke relative impact point se lo. Zero hits ko Unknown rakho. Same FightID dobara insert mat karo.

```text
append completed record
retain latest 5
if valid fights < 3: Balanced
else if bow used in majority: ShieldAdvance
else if right hits > half of all hits: GuardRight
else if left hits > half of all hits: GuardLeft
else: Balanced
```

Pehle next encounter mein stance dikhao. Shield advance mein flank open aur side guard mein opposite arm slow rahe. Har attack ke baad recovery window do. Repeated overlaps se same swing ka damage dobara na lage. PC dodge aur VR short-step button dono se escape possible ho.

Test cases — empty history, equal left/right, three bow wins, loss with zero hits, duplicate ID aur sixth record par oldest eviction.
