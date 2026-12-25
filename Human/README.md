# Tumhara kaam • Game director aur playtester

Tumhe C++ likhne ki zaroorat nahi hai. Tum decide karoge ki game kaisa feel hona chahiye. Coding model setup inspect karega, files banayega, bugs fix karega aur available tests chalayega.

## Aaj kya karna hai?

1. Coding model mein PRASHANT9559/game ki docs/echorya-pc-vr branch kholo. Check karo ki AI aur Human dono folders dikh rahe hain.
2. [AI prompt](../AI/README.md) ka pehla code block bhejo. Shuruaat T00 se hai. Agar model sirf chat kar sakta hai toh file editing aur build access wala coding workspace use karo.
3. Model ko batao ki Unreal Engine kaunsa installed hai, agar pata ho. Headset nahi hai toh “VR pending” bol do. PC ka kaam jaari reh sakta hai.
4. Jab model playable build de tab [test sheet](Playtest.md) ka matching task karo. Agar sirf source files mili hain toh model se build status aur exact launch steps lo. Markdown file se game launch nahi hota.

## Setup sirf tab jab local build chahiye

Windows par Epic Games Launcher → Unreal Engine → Library mein installed version dekho. Existing project ka compatible version use karo. C++ build ke liye Visual Studio Installer mein Game development with C++ workload aur matching Windows SDK check karo. Install se pehle storage dekho. Packaged demo khelne ke liye editor install aam taur par zaroori nahi hai.

PC VR ke liye headset ka PC connection aur vendor ke OpenXR runtime ko check karo. Pehle clear play area aur boundary set karo. Discomfort ho toh turant headset utaaro.

## Faisle tumhare

- Story ka emotion, creature look, difficulty aur controls ka feel approve karna.
- Paid assets ya software par kharch, licences aur public release decide karna.
- Real hardware ka feedback dena. AI tumhari baat [progress file](../AI/Progress.md) mein record karega.

Pehle simple grey blocks bhi theek hain. Pehla sawaal hai ki chhote hone par tumhe khud gate ka raasta samajh aaya ya nahi.
