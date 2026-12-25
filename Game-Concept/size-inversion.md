# Apple, mango aur scale

| Form | Design height | Normal ke relative | Ability |
|---|---:|---:|---|
| Tiny • apple | 1 ft | 1/6 | Roots, stealth, trap pin |
| Normal | 6 ft | 1 | Tools, diary, conversation |
| Giant • mango | 15 ft | 2.5 | Trunk push, heavy objects |

## Blueprint flow

UseFruit → target form select → feet ko ground par anchor karo → target capsule aur overhead space check karo → clear ho toh transition → inventory ek baar update karo → UI aur save state sync karo.

- Block hone par fruit consume mat karo. “Yahan jagah kam hai” aur nearest clearing ka hint do. Normal return free hai, tunnel mein auto-grow kabhi nahi.
- Har size ka capsule, eye height, reach aur movement speed alag tune karo. Mesh badalne se collision khud sahi hai aisa assume mat karo.
- PC par short blend aur reduced-motion fade do. VR mein user-triggered fade, tracking active aur calibrated floor rakho. Camera rig aur world scale ko ek saath multiply mat karo. Dono hands ki reach actual headset par test karo.
- Agar player last apple waste kare toh source par replacement mile. Giant form mein cave entry block karo. Save load par unsafe position mile toh matching safe anchor use karo.

**Pass** — Teeno forms se height marker, pickup, teleport, low ceiling, checkpoint aur normal return test karo. Failed transform par inventory unchanged rahe.
