# Performance targets aur measurement

Proposed starting targets. Abhi measured FPS ya RAM saving available nahi hai.

| Mode | Test target | Frame time |
|---|---|---|
| Monitor 1080p | 60 fps | 16.67 ms |
| PC VR headset 90 Hz | 90 fps | 11.11 ms |
| Supported 72 Hz mode | 72 fps | 13.89 ms |

Same packaged build par beach, dense grass, transformation aur bridge scene teen baar chalao. CPU game thread, render thread, GPU time, peak memory, frame spikes aur VR dropped/reprojected frames log karo. Unreal Insights, stat unit aur headset runtime timing use karo.

- Desktop aur VR quality presets alag. VR baseline mein simple lighting, emissive plants, limited shadows aur foliage LOD test karo. Expensive rendering features ko hardware par compare karke enable karo.
- Door ke AI updates kam karo. Sirf camera se bahar jaane par quest actor destroy mat karo. Mission state streaming se independent rakho.
- Budget miss ho toh sabse expensive pass identify karo, ek setting badlo aur same route repeat karo. Clues aur hiding cover low settings par bhi visible rahein.

| Build / CPU / GPU / headset | Mode / resolution | Scene | p95 CPU / GPU ms | Drops | Result |
|---|---|---|---|---|---|
| Pending | — | — | — | — | Untested |
