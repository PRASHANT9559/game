# Development aur release checklist

## Beginner roadmap

| Milestone | Practice | Kab aage badhein |
|---|---|---|
| Week 1 | Editor, Actors, collisions, Blueprint events | Cube ko E se pick aur drop kar sako |
| Week 2 | Enhanced Input, OpenXR, grab aur ray | Wahi cube headset aur gamepad se chale |
| Week 3 | Capsule, traces, size component | Apple gate puzzle dono modes mein pass |
| Week 4 | NavMesh, patrol, health aur save | Snake se bach kar checkpoint reload ho |
| Prototype | [Mission](workflow.md) simple blocks mein | Naya tester bina help ke diary tak aaye |
| Vertical slice | Final quality ka ek chhota section | Controls, audio, visuals aur frame timing review pass |

Weeks learning targets hain. Headset test pending ho toh VR ko verified mark mat karo. Prototype ke baad hi full team aur budget estimate revise karo.

## Content pipeline

- **Art** — Beach ka amber tower, jungle ki pale roots aur cave ke violet crystals. Silhouette aur patterns se bhi directions clear hon. Pehle ek hero prop, ek foliage set aur ek snake finish karo.
- **Animation** — Snake idle, patrol, coil, strike, recovery. Kairo ear turn, trapped, freed, follow. Grip aur foot contact teeno sizes par check karo.
- **Audio** — Meera ki teen seetiyan, snake hiss aur clearing ka wind cue alag layers mein rakho. Dialogue par music duck karo. Captions mein direction aur speaker ho. Haptics optional.
- **UI** — Objective ek line mein ho. Journal se last recording replay ho. Hindi aur English string tables, subtitle size aur high contrast test karo.
- **Engineering** — Blueprints se start karo. Git LFS mein uasset aur umap track karo. Config, Content, Source aur project file version karo. Saved, Intermediate aur DerivedDataCache exclude karo. Clean checkout se package test karo.

## Playtest sheet

Har run mein build, mode, hardware, completion time, help requests, discomfort aur blocker record karo. Discomfort par session stop karo.

- [ ] Fresh desktop launch bina headset. Gamepad-only aur keyboard-only menus usable.
- [ ] VR seated aur standing mein floor item grab, turn, pause aur skip possible.
- [ ] Apple waste, blocked growth aur cave return se player permanently trapped nahi hota.
- [ ] Snake strike ka warning clear hai. Death ke baad duplicate reward nahi.
- [ ] [Cross-mode save](PC-VR.md) dono directions mein pass.
- [ ] Muted sound aur low graphics mein bhi puzzle solve hota hai.
- [ ] [Performance log](Optimization/performance.md) fill hua. Crash aur progression blocker fix karke retest kiye.

## Release se pehle

Assets ke creator, source, licence, commercial rights aur receipt record karo. Title availability, music aur voice permissions check karo. Hardware matrix par minimum specs verify karo. Store page par desktop, PC VR aur tested controllers clearly list karo. Actual gameplay footage use karo. Backup restore aur patch ke baad old saves test karo.
