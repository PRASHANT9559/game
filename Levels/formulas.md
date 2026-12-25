# Endless mode ke starting rules

Campaign ke encounters designer place karega. Endless mein N positive integer hai. Ye tuning defaults hain, hardware benchmarks nahi.

```text
tier = floor((N - 1) / 10)
activeSnakeCap = min(3 + tier, 8)
snakeSpeedCmPerSec = min(150 + 10 * tier, 240)
```

| N | Max active | Speed cm/s |
|---|---:|---:|
| 1 | 3 | 150 |
| 11 | 4 | 160 |
| 51 | 8 | 200 |
| 10000 | 8 | 240 |

Cap ek upper limit hai. Valid spawn points kam hon toh kam enemies rakho. Player ke saamne spawn mat karo. Late difficulty mein routes, cover aur predator timing change karo. Attack warning window ko safe rakho.

Mission choose karne ke liye [validated templates](../Missions/random-generator.md) use karo. Save mein seed, generator version aur resolved mission IDs rakho.
