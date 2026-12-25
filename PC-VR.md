# Ek campaign, do tarike

Pehla target Windows monitor aur OpenXR-compatible PC VR hai. Standalone Quest ko alag hardware test ke baad scope mein lao. Ye proposed defaults hain.

## Launch aur input

Desktop default se bina headset aur bina running XR runtime ke boot ho. VR launch par headset unavailable ho toh Retry ya Desktop do. Headset disconnect par pause aur checkpoint preserve karo. Mode badalne ke liye pehle save karke doosre mode mein relaunch support karo.

| Action | Keyboard / mouse | Gamepad | VR controllers |
|---|---|---|---|
| Move / turn | WASD / mouse | Left / right stick | Left stick / right snap turn |
| Interact | E | X | Grip near object ya ray + trigger |
| Fruit use | Q | Y | Wrist menu se select aur confirm |
| Attack / guard | Left / right click | RT / LT | Swing ya trigger / off-hand guard button |
| Companion call | C | D-pad up | Dominant hand primary button |
| Inventory | Tab | View | Off-hand primary button |
| Pause / skip | Esc / hold Space | Menu / hold A | Off-hand secondary / hold dominant primary in scene |

Context badalte hi prompts update karo. Skip ke waqt companion call disable rakho. Controls remap, hold/toggle aur left-hand swap allow karo.

## Camera aur UI

- PC first person mein FOV, sensitivity, invert Y, head bob off, readable HUD aur scalable text. Inventory khulne par cursor capture release karo.
- VR tracking hamesha active. Teleport aur snap turn default, smooth move/turn optional. Seated height, recenter, reach assist, vignette aur vibration sliders do. System menu buttons reserve rakho.
- Teleport destination par current size ki clearance, floor aur locked gates check karo. Tiny tunnel ko normal player teleport se bypass na kare.
- Important clue sound + subtitle + icon se mile. Wrist journal ko panel ki tarah saamne pin kar sakein. Cutscene mein camera ko zabardasti mat ghumao.

## UE5 mein kaise jodein

Enhanced Input mein IMC_Desktop, IMC_Gamepad aur IMC_VR banao. BP_PCCharacter aur BP_VRPawn apne camera aur input handle karein. Dono BPI_Interactable ko same request bhejein. PC crosshair trace aur VR hand overlap mein same range aur line-of-sight validate karo.

BP_SizeComponent size, BP_HealthComponent damage aur BP_MissionManager objectives own karein. UI inke events sune. Fruit pickup ka reward sirf ek baar do, chahe do controllers ek saath grab karein.

## Shared local save

SaveGame mein version, checkpoint ID, form, health, inventory IDs, companion status, mission step, open gates aur story choices rakho. Input settings aur calibration per mode alag rakho. Headset pose save mat karo. Load par world flags pehle apply karo, phir safe spawn validate karo. Corrupt slot par backup offer karo.

**Pass test** — PC par Kairo bachao → save → VR se wahi slot kholo → trunk hatao → desktop par reload karo. Kairo saath ho, trunk khula ho aur item duplicate na ho. Reverse direction mein bhi test karo.
