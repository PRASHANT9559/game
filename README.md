# Echorya — The Living Island

**Unreal Engine 5 · Single-player survival adventure · Windows PC aur PC VR**  
Working title | Pre-production | Gameplay aur hardware support abhi testing ke liye planned hain.

Meera ki aakhri recording ek aise island se aayi hai jo har toofan ke baad apna raasta badal leta hai. Aarav ban kar uski talaash karo. Chhote hokar jadon mein ghuso, bade hokar raasta kholo aur faisla karo ki island ki kitni taakat lena theek hai.

## Kaam kaise shuru karein

- **Tum** — [Human guide](Human/README.md) mein setup aur bina coding ke playtest steps dekho.
- **Coding model** — [Copy-paste prompt](AI/README.md) se start karo. [Task list](AI/Tasks.md) mein pehla goal apple aur gate hai.
- **Dono** — [Progress](AI/Progress.md) par dekho kya bana, kya test hua aur agla kaam kya hai. Ye planning documents hain. Game chalane ke liye UE project aur build chahiye.

## Pehle ye padho

1. [Game ka vision](Game-Concept/overview.md) aur [7 chapters ki kahani](Story.md)
2. [Pehla playable mission aur development order](workflow.md)
3. [PC aur VR controls, camera, saves aur comfort](PC-VR.md)
4. [Size badalne ke rules](Game-Concept/size-inversion.md) aur [mission generator](Missions/random-generator.md)
5. [Production checklist aur playtest](Production.md) aur [performance budget](Optimization/performance.md)

**Aaj ka pehla kaam** — UE5 mein ek kamra, ek apple aur ek chhota gate banao. Monitor aur headset dono se test karo ki apple lene ke baad gate se guzarna possible hai.

## Purane ideas ka index

Neeche original research notes hain. Inmein purane naam, film references, example code aur alternate rules milenge. Upar ke design docs aur unse linked updated rules ko priority do. [Purane workflow diagrams](workflow-archive.md) future experiments ke liye hain. Release ke liye apne characters, art, audio aur legally usable assets chahiye.

> Har folder me **workflow.md** hai (system flow + Mermaid diagram).
> Jahan randomness hai wahan **random-parts.md** ya per-animal
> **random_combination.md** bhi hai (random entity ke saare parts —
> colour, size, type, etc.).

### 1. [Unreal-Engine](Unreal-Engine/) — UE Basics

| File | Kya hai isme |
|------|--------------|
| [intro.md](Unreal-Engine/intro.md) | UE kya hai, history, free-to-use license |
| [features.md](Unreal-Engine/features.md) | Nanite, Lumen, Blueprint, industry use cases |
| [pc-requirements.md](Unreal-Engine/pc-requirements.md) | Minimum vs recommended PC specs |
| [vr-support.md](Unreal-Engine/vr-support.md) | VR template, headsets, popular VR games |
| [workflow.md](Unreal-Engine/workflow.md) | Project setup workflow |

### 2. [City-Maps](City-Maps/) — 4 City Maps Merge

| File | Kya hai isme |
|------|--------------|
| [merge-methods.md](City-Maps/merge-methods.md) | World Composition vs Level Streaming |
| [steps.md](City-Maps/steps.md) | Step-by-step merge guide |
| [precautions.md](City-Maps/precautions.md) | Lighting conflict, landscape, checklist |
| [workflow.md](City-Maps/workflow.md) | Merge workflow |

### 3. [Game-Concept](Game-Concept/) — Core Game Idea

| File | Kya hai isme |
|------|--------------|
| [overview.md](Game-Concept/overview.md) | Journey 2 + Avatar 2 mashup, core loop |
| [island.md](Game-Concept/island.md) | Island, bioluminescence, locations, water |
| [size-inversion.md](Game-Concept/size-inversion.md) | Giant/Ant fruit system |
| [workflow.md](Game-Concept/workflow.md) | Gameplay workflow |
| [random-parts.md](Game-Concept/random-parts.md) | Island/props/fruit ke random parts |

### 4. [Missions](Missions/) — Dynamic Quests

| File | Kya hai isme |
|------|--------------|
| [dynamic-quests.md](Missions/dynamic-quests.md) | Dynamic quest system, 3 random tables |
| [random-generator.md](Missions/random-generator.md) | Mission type + item + location logic |
| [examples.md](Missions/examples.md) | Rescue, Antique Hunter, Botanist, rewards |
| [workflow.md](Missions/workflow.md) | Mission lifecycle workflow |
| [random-parts.md](Missions/random-parts.md) | Mission ke random parts |

### 5. [Levels](Levels/) — 10,000 Procedural Levels

| File | Kya hai isme |
|------|--------------|
| [10k-levels.md](Levels/10k-levels.md) | Procedural concept, random seed, decoder |
| [formulas.md](Levels/formulas.md) | Snake count/speed/mission formulas + pseudocode |
| [progression.md](Levels/progression.md) | Level 1–100, 1000–5000, 5000–10000, tsunami |
| [workflow.md](Levels/workflow.md) | Level generation pipeline |
| [random-parts.md](Levels/random-parts.md) | Level ke random parts |

### 6. [Real-Time-Sync](Real-Time-Sync/) — Time & Weather

| File | Kya hai isme |
|------|--------------|
| [api-sync.md](Real-Time-Sync/api-sync.md) | Location/time + OpenWeatherMap + Sky Atmosphere |
| [modes.md](Real-Time-Sync/modes.md) | Manual/Auto modes, 3 fail-safe modes |
| [fallback.md](Real-Time-Sync/fallback.md) | Offline PC-time fallback, zero crash |
| [workflow.md](Real-Time-Sync/workflow.md) | Sync loop workflow |
| [random-parts.md](Real-Time-Sync/random-parts.md) | Dynamic weather event parts |

### 7. [Database](Database/) — Schema Design

| File | Kya hai isme |
|------|--------------|
| [animal-schema.md](Database/animal-schema.md) | Master animal table (all columns) |
| [tools.md](Database/tools.md) | Tools, weapons, light, navigation items |
| [zones.md](Database/zones.md) | Forest/Ocean/Cave/Floating spawn logic |
| [workflow.md](Database/workflow.md) | Data table → spawn workflow |
| [random-parts.md](Database/random-parts.md) | Master random entity parts (28 parts) |

### 8. [animals](animals/) — 23 Animals (Deep Folders)

> Har animal ka apna folder hai: `animals/<slug>/`.
> Har folder me **8 files**: `README.md`, `workflow.md`, `random_combination.md`,
> `friend_or_foe.md`, `attack.md`, `loot.md`, `spawn.md`, `animation.md`.
>
> Example: [`animals/snake/README.md`](animals/snake/README.md)

| File | Kya hai isme |
|------|--------------|
| [README.md](animals/README.md) | All 23 animals ka index |
| [workflow.md](animals/workflow.md) | Spawn → friend/foe → interaction flow |
| [friend-or-foe.md](animals/friend-or-foe.md) | Global `is_friend` boolean + damage/benefit |
| [damage-system.md](animals/damage-system.md) | Player health + damage formula |
| [random-combinations.md](animals/random-combinations.md) | Har animal ke combinations ka math |
| [data-schema.md](animals/data-schema.md) | 28-field master schema for any animal |
| [sea.md](animals/sea.md) | Shallow, mid, deep ocean animals |
| [land.md](animals/land.md) | Reptiles, forest, floating mountain animals |
| [behavior.md](animals/behavior.md) | Aggressive/friendly/scared, poison system |

**Animal folders:** snake, crocodile, tiger, cheetah, bear, dog, eagle,
banshee, shark, dolphin, turtle, frog, crab, lobster, shrimp, octopus,
squid, whale, pufferfish, electric_eel, ape, direhorse, thanator.

### 9. [Pets](Pets/) — Companion System

| File | Kya hai isme |
|------|--------------|
| [pet-types.md](Pets/pet-types.md) | Dog, tiger, eagle, dolphin abilities |
| [taming.md](Pets/taming.md) | Taming logic, feeding, loyalty, scaling |
| [commands.md](Pets/commands.md) | Hand gestures, whistle, VR interaction |
| [workflow.md](Pets/workflow.md) | Taming → combat workflow |
| [random-parts.md](Pets/random-parts.md) | Pet ke 20 random parts |

### 10. [Customization](Customization/) — Skins & Animations

| File | Kya hai isme |
|------|--------------|
| [skins.md](Customization/skins.md) | Free/game-unlocked/paid skins, F2P model |
| [emotes.md](Customization/emotes.md) | Victory dance, fear, pet interaction |
| [animations.md](Customization/animations.md) | Animation state machine, locomotion |
| [workflow.md](Customization/workflow.md) | Unlock → apply workflow |
| [random-parts.md](Customization/random-parts.md) | Skin/emote/loot ke random parts |

### 11. [Optimization](Optimization/) — Performance

| File | Kya hai isme |
|------|--------------|
| [culling.md](Optimization/culling.md) | Frustum + occlusion culling, draw distance |
| [world-partition.md](Optimization/world-partition.md) | Grid streaming, HLOD, Nanite |
| [performance.md](Optimization/performance.md) | 90+ FPS VR target, profiling, checklist |
| [workflow.md](Optimization/workflow.md) | Render pipeline workflow |

### 12. [Beastman](Beastman/) — Character System

| File | Kya hai isme |
|------|--------------|
| [body.md](Beastman/body.md) | Hands, legs, eyes, skin, back upgrade table |
| [upgrades.md](Beastman/upgrades.md) | Mutation chamber, DNA, combinations |
| [work.md](Beastman/work.md) | Backend structs, stat calc, VR layer |
| [workflow.md](Beastman/workflow.md) | Upgrade workflow |
| [random-parts.md](Beastman/random-parts.md) | Body part ke 12 random parts |

### 13. [Boss-Fight](Boss-Fight/) — 4-Armed Boss

| File | Kya hai isme |
|------|--------------|
| [schema.md](Boss-Fight/schema.md) | Boss schema, 4 hand weapons, stats |
| [combat.md](Boss-Fight/combat.md) | VR fighting, arm cutting, pet assist |
| [reward.md](Boss-Fight/reward.md) | Diamond reward, victory sequence |
| [workflow.md](Boss-Fight/workflow.md) | Encounter → reward workflow |
| [random-parts.md](Boss-Fight/random-parts.md) | Boss ke 20 random parts |

### 14. [Adaptive-AI](Adaptive-AI/) — Learning Boss

| File | Kya hai isme |
|------|--------------|
| [records.md](Adaptive-AI/records.md) | Last 5 fights, circular queue, tracking |
| [counter-strategy.md](Adaptive-AI/counter-strategy.md) | Boss counters, behavior modes |
| [code.md](Adaptive-AI/code.md) | Full backend implementation |
| [workflow.md](Adaptive-AI/workflow.md) | Learning loop workflow |
| [random-parts.md](Adaptive-AI/random-parts.md) | AI decision ke 12 parts |

### 15. [Dialogues](Dialogues/) — Boss Taunts

| File | Kya hai isme |
|------|--------------|
| [taunts.md](Dialogues/taunts.md) | Time/strategy-based dialogues |
| [audio.md](Dialogues/audio.md) | Spatial audio, haptics, selection logic |
| [workflow.md](Dialogues/workflow.md) | Dialogue selection workflow |
| [random-parts.md](Dialogues/random-parts.md) | Dialogue ke 12 random parts |

### 16. [Death-Scene](Death-Scene/) — Defeat Cinematic

| File | Kya hai isme |
|------|--------------|
| [scene.md](Death-Scene/scene.md) | Out-of-body camera, brutal cinematic |
| [respawn.md](Death-Scene/respawn.md) | Auto respawn loop, 15 sec timer |
| [safety.md](Death-Scene/safety.md) | VR comfort, neon blood, age rating |
| [workflow.md](Death-Scene/workflow.md) | Death → respawn workflow |

### 17. [Extra-Ideas](Extra-Ideas/) — Bonus Systems

| File | Kya hai isme |
|------|--------------|
| [dna-crafting.md](Extra-Ideas/dna-crafting.md) | Genetic mutation crafting |
| [living-weapons.md](Extra-Ideas/living-weapons.md) | Symbiotic living weapons |
| [ecosystem-memory.md](Extra-Ideas/ecosystem-memory.md) | World memory + echo zones |
| [tsunami.md](Extra-Ideas/tsunami.md) | Cataclysm every 500th level |
| [workflow.md](Extra-Ideas/workflow.md) | Bonus systems workflow |
| [random-parts.md](Extra-Ideas/random-parts.md) | DNA/weapon/event ke random parts |

### Root Files

| File | Kya hai isme |
|------|--------------|
| [README.md](README.md) | Yeh index |
| [STRUCTURE.md](STRUCTURE.md) | Deep folder convention + naming rules |
| [workflow.md](workflow.md) | Master game workflow (12 Mermaid diagrams) |

---

## 🎲 Random Systems

Jahan bhi randomness use hoti hai, wahan ka detailed parts breakdown:

| System | File | Kitne Parts |
|--------|------|-------------|
| Island / props / fruits | [Game-Concept/random-parts.md](Game-Concept/random-parts.md) | 11 + 7 + 5 |
| Missions | [Missions/random-parts.md](Missions/random-parts.md) | 14 |
| Levels | [Levels/random-parts.md](Levels/random-parts.md) | 21 |
| Weather events | [Real-Time-Sync/random-parts.md](Real-Time-Sync/random-parts.md) | 10 + 6 |
| Master animal schema | [Database/random-parts.md](Database/random-parts.md) | 28 |
| Animals (all 23) | [animals/random-combinations.md](animals/random-combinations.md) | 8–9 per animal + 7 shared |
| Pets | [Pets/random-parts.md](Pets/random-parts.md) | 20 |
| Cosmetics / loot | [Customization/random-parts.md](Customization/random-parts.md) | 12 + 6 |
| Beastman body | [Beastman/random-parts.md](Beastman/random-parts.md) | 12 |
| Boss | [Boss-Fight/random-parts.md](Boss-Fight/random-parts.md) | 20 |
| Adaptive AI | [Adaptive-AI/random-parts.md](Adaptive-AI/random-parts.md) | 12 |
| Dialogues | [Dialogues/random-parts.md](Dialogues/random-parts.md) | 12 |
| DNA / weapons / cataclysm | [Extra-Ideas/random-parts.md](Extra-Ideas/random-parts.md) | 9 + 7 + 6 + 6 |

---

## Original upload ke stats

| Item | Count |
|------|-------|
| Top-level sections | 17 |
| Animal subfolders | 23 |
| Markdown files | 273 |
| `workflow.md` files | 41 (17 sections + 23 animals + 1 master) |
| `random-parts.md` files | 12 |
| `random_combination.md` files | 23 (one per animal) |
| `friend_or_foe.md` files | 23 (one per animal) |
| Source pages | 48 |
| Mermaid diagrams | 12 + per-folder flows |

## 📝 Legend

- ✅ = PDF me clearly defined
- 🛠 = Backend/logic idea
- 💡 = Extra suggestion (PDF se aage)
- 🎲 = Random / procedural part
