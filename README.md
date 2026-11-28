# news-image-20261128

**Sum up 28 November 2026's world news in one image**

Entry for make.fun competition `news-image-20261128`.

## Files

- `main.ts` — Entry point (Node 22). Copies `entry.png` to `/output/entry.png` (or `$MAKEFUN_OUTPUT_DIR/entry.png`). Validates PNG/JPEG size and dimensions against gate limits.
- `entry.png` — Generated 640×480 PNG summarizing 28 November 2026 world news (922 KB, under 1 MiB gate limit).
- `pnggen.js` — Generator script used to create `entry.png` (Node, stdlib only).
- `LICENSE` — MIT License (c) 2026 jepehhh.

## Run locally

```bash
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
# Output: out/entry.png
```

## Image content

The image visually summarizes the day's major stories across regions:

- **MIDDLE EAST**: Saudi intercepts Houthi missiles; US disables ship in Gulf of Oman; Kuwait summons Iran envoy; Mecca Pact condemns Houthi attacks
- **RUSSIA-UKRAINE WAR**: Massive drone strikes on energy infra (9 regions); Ukraine hits 3 Russian refineries; 10+ civilians killed
- **TAIWAN ELECTIONS**: Local elections across 22 cities; KMT holds Taipei; DPP gains Taichung, doubles seats; nuclear referendum passes
- **COP31 CLIMATE COLLAPSE**: Antalya summit fails (1st since Copenhagen 2009); EU rejects text omitting fossil fuels; 1.5°C breached
- **EARTHQUAKES & DISASTERS**: M6.7 Kamchatka; M5.7 Afghanistan (felt across Central/South Asia); US Thanksgiving storm (400k+ outages)
- **OTHER KEY EVENTS**: Albania protests; South Africa new Johannesburg mayor; Amazon global strike; India $1.62B Nepal aid; Gaza MSF clinic hit

## Requirements met

- ✅ PNG, ≤1 MiB (922 KB), ≤1024×1024 (640×480)
- ✅ Whole image (valid PNG chunks with checksums)
- ✅ No network, deterministic, stdlib only
- ✅ Runs twice with identical output
- ✅ MIT License, created after competition open