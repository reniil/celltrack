# CellTrack — Cell Tower Triangulation Tracker

## Overview
A free, open-source cell tower triangulation and tracking system. Works in any browser.

## Quick Start

### Option 1: Open Directly
1. Save the `index.html` file
2. Double-click to open in any browser
3. No installation needed!

### Option 2: Deploy to Netlify
1. Push to GitHub
2. Connect to Netlify
3. Live URL in 2 minutes

## Features

- 🔴 **Live Map** - Dark theme with CartoDB tiles
- 📡 **Tower Input** - Manual entry or API lookup
- 🎯 **Triangulation** - RSSI weighted centroid algorithm
- 📊 **Fix History** - Save and replay positions
- 📤 **CSV Export** - Download all fixes
- 🔥 **Demo Mode** - Simulate urban/suburban/rural scenarios

## API Integration

**OpenCelliD** (free tier: 1000 requests/day)
- Register: https://opencellid.org
- Paste API key in the "API CONFIG" field
- Real tower coordinates from database

## Getting Real Data From Phone

**Android:**
- Dial `*#*#4636#*#*` → Phone Information
- Note: MCC, MNC, LAC, Cell ID, RSSI
- Move to 3+ locations, add towers

**iOS:**
- Use `CellMapper` or `Network Cell Info Lite` apps

## Algorithm

**Primary:** RSSI Weighted Centroid
```
Weight = 10^((RSSI+100)/20)
Position = weighted average of all towers
```

**With TA:** Hybrid Mode
```
TA × 78m = distance from tower
Blend: 60% RSSI + 40% TA
```

## Accuracy

| Environment | Expected Accuracy |
|-------------|-------------------|
| Urban (3+ towers) | 100–500m |
| Suburban | 500m–2km |
| Rural | 2–10km |
| With GPS | 3–10m |

## Legal Notice

⚠️ **Only track devices you own or have explicit written consent to monitor.**

Unauthorized tracking is illegal in virtually all jurisdictions.

## License

MIT License - Free for personal and commercial use.
