<div align="center">

# AH Price Checker

**Marks Auction House listings with buyout prices lower than vendor sell prices for World of Warcraft Vanilla 1.12.**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
![WoW Version](https://img.shields.io/badge/WoW-1.12.x-orange.svg)

</div>

---

## Table of Contents
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Installation](#installation)
- [Requirements](#requirements)
- [Usage](#usage)
- [Advanced Usage](#advanced-usage)
- [Troubleshooting](#troubleshooting)
- [Known Limitations](#known-limitations)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

AH Price Checker is a standalone World of Warcraft Vanilla (1.12.x) addon that compares Auction House buyout prices against vendor sell prices. Qualifying listings display green profit amount and profit percentage overlays, and auction tooltips can show buyout price per unit for stacked items.

---

## Key Features
- **Profit Detection**: Highlights items where the auction buyout price is lower than the vendor sell price.
- **Visual Indicators**: Shows profit amount and profit percentage on matching auction listings.
- **Unit Price Tooltips**: Appends `Buyout/unit:` to auction tooltips for stacks of more than 1 item.
- **Dual Data Sources**: Uses [VendorPriceScan](https://github.com/Devilquest/VendorPriceScan) scanned data, a custom static database (`AHPriceChecker_VendorPrices.lua`), or both combined.
- **Configurable Data Merging**: Priority setting (`prioritizeScannedData`) controls which source overrides when combining data sources.
- **Toggle Controls**: Checkboxes at the top of the Auction House window enable or disable profit highlighting and unit price tooltips.
- **Indexed Price Lookups**: Stores merged vendor prices keyed by numeric item ID for constant-time lookups across large databases.

---

## Installation

### Method 1: Direct Download (Recommended)
1. Click the **`<> Code`** button at the top of the repository page.
2. Select **Download ZIP**.
3. Extract the ZIP file.
4. Rename the folder from `AHPriceChecker-main` to `AHPriceChecker` (remove `-main`).
5. Move the `AHPriceChecker` folder to `World of Warcraft/Interface/AddOns/`.
6. Restart WoW or type `/reload` in-game.

### Method 2: Git Clone
Navigate to the WoW installation folder's `Interface/AddOns/` directory and run:
```bash
git clone https://github.com/Devilquest/AHPriceChecker.git
```

### Verification
After installation, the folder structure should match:
```text
World of Warcraft/
└── Interface/
    └── AddOns/
        └── AHPriceChecker/
            ├── AHPriceChecker.toc
            ├── AHPriceChecker_Constants.lua
            ├── AHPriceChecker.lua
            └── AHPriceChecker_VendorPrices.lua
```

**Common Issues:**
- **Incorrect (too nested)**: `AddOns/AHPriceChecker-main/AHPriceChecker/`
- **Correct**: `AddOns/AHPriceChecker/`

---

## Requirements
- **Game Version**: World of Warcraft 1.12.x (Vanilla).
- **Dependencies**: None (standalone addon).

**At least one of the following price data sources is required:**

### Option 1: VendorPriceScan Addon (Recommended for Active Players)
- Install and enable [VendorPriceScan](https://github.com/Devilquest/VendorPriceScan).
- Visit vendors to scan and save prices.
- **Important**: [VendorPriceScan](https://github.com/Devilquest/VendorPriceScan) must remain **enabled** for AHPriceChecker to access its data.

### Option 2: Custom Price Database (Manual Setup)
- Edit `AHPriceChecker_VendorPrices.lua` with manual price entries.
- See [Advanced Usage](#advanced-usage) for format examples.

### Option 3: Both Combined
- Use a custom database as a baseline.
- Enable [VendorPriceScan](https://github.com/Devilquest/VendorPriceScan) for newly scanned vendor prices.
- Scanned prices override static database entries by default (configurable).

---

## Usage

### Basic Usage
1. Open the Auction House.
2. Browse or search for items as usual.
3. Profitable listings display green text with the profit amount and percentage.
4. Use the **Profit Items** and **Show Unit Prices** checkboxes (top of the Auction House window) to toggle each feature on or off.

**Display Example:**
```text
[Item Name]                    [Buyout: 10s]
                               15s 30c
                               60%
```
*Buying at `10s` and vendoring for `25s 30c` = `15s 30c` profit (`floor(1530 / 2530 * 100) = 60%`).*

### Slash Commands
- `/ahpc` or `/ahpricechecker`: Display detailed addon information including loaded data sources, item counts, and merge statistics.

### Checkbox Controls
Two checkboxes appear at the top of the Auction House window:
- **Profit Items** (checked by default): Shows or hides profit indicators on qualifying listings.
- **Show Unit Prices** (checked by default): Shows or hides `Buyout/unit:` in auction tooltips for stacks larger than 1.

*Note: Both checkboxes reset to enabled each time the Auction House opens.*

---

## Advanced Usage

### Data Sources Integration

#### Using VendorPriceScan (Dynamic)
1. Install and enable [VendorPriceScan](https://github.com/Devilquest/VendorPriceScan).
2. Visit vendors so bag item prices are scanned and saved.
3. Run `/reload` after scanning to make new data available to AHPriceChecker.

*Important: New scans made during a session are not visible until `/reload` or logout.*

#### Using Custom Database (Static)
Edit `AHPriceChecker_VendorPrices.lua` with custom price data:

```lua
AHPriceChecker_Data = {
    [2592] = {
        ["itemName"] = "Wool Cloth",  -- Optional
        ["vendorPrice"] = 50,         -- Required (copper)
    },
    [1206] = {
        ["itemName"] = "Moss Agate",
        ["vendorPrice"] = 500,
    },
}
```
- `vendorPrice` must be in copper (`1g = 10000c`).
- `itemName` is optional (readability only).
- Find item IDs on [Wowhead Classic](https://www.wowhead.com/classic/).

### Data Priority Configuration
When using both sources, control which takes priority by editing `AHPriceChecker_Constants.lua`:

```lua
AHPriceChecker.SETTINGS = {
    prioritizeScannedData = true  -- Change to false if needed
}
```
- **`true` (Default)**: Personal scans override the local database.
- **`false`**: Local database overrides personal scans (for curated static databases).

### Data Synchronization Flow
1. Open WoW -> Data loads and merges.
2. Scan vendors with `VendorPriceScan` -> Data updates inside `VendorPriceScan` only.
3. Visit the Auction House -> AHPriceChecker still uses the data loaded at startup.
4. Run `/reload` -> Newly scanned prices are now visible.

---

## Troubleshooting
- **`"No price data available"`**: Enable [VendorPriceScan](https://github.com/Devilquest/VendorPriceScan) and scan vendors, or add data to `AHPriceChecker_VendorPrices.lua`, then run `/reload`.
- **Items do not show profit**: Check the **Profit Items** checkbox, confirm buyout is lower than vendor price, verify the item is in the database, and run `/reload`.
- **Newly scanned items do not appear**: Run `/reload` after scanning.
- **`VendorPriceScan` data not loading**: Confirm `VendorPriceScan` is enabled and merchants have been visited.

---

## Known Limitations
- **Reload Required**: Requires `/reload` to see newly scanned [VendorPriceScan](https://github.com/Devilquest/VendorPriceScan) data.
- **Dependency Scope**: Cannot access [VendorPriceScan](https://github.com/Devilquest/VendorPriceScan) data if that addon is disabled.
- **Buyout Only**: Evaluates buyout prices only (bid prices are ignored).
- **WoW Version**: Compatible only with World of Warcraft 1.12.x (Vanilla).

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

### Related Projects
- **[VendorPriceScan](https://github.com/Devilquest/VendorPriceScan)**: WoW 1.12 addon for scanning and storing item vendor prices.
- **[AHPriceMemory](https://github.com/Devilquest/AHPriceMemory)**: WoW 1.12 addon that remembers and auto-fills Auction House prices per item and stack size.
- **[MageUtility](https://github.com/Devilquest/MageUtility)**: WoW 1.12 interface for Mage teleports, portals, and mana gems.
- **[RaidConsumableChecker](https://github.com/Devilquest/RaidConsumableChecker)**: WoW 1.12 raid consumable tracker with inventory counts and buff timers.

---

## Changelog

### [1.0.0]
- **Added**: Initial release.
  - **Auction profit overlays**: Profit detection and green overlays on listings priced below vendor sell value.
  - **Unit price tooltips**: `Buyout/unit:` display in auction tooltips for stacked items.
  - **Dual data source merging**: Support for [VendorPriceScan](https://github.com/Devilquest/VendorPriceScan) and custom price databases with configurable priority.
  - **Auction Frame controls**: **Profit Items** and **Show Unit Prices** checkboxes and `/ahpc` status command.

---

## License
This project is licensed under the [MIT License](LICENSE).

Copyright &copy; 2026 Devilquest.

---

## Donations
**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
