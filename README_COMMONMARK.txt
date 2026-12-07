# APH-Broker (Guild Trader Auto List)

Lists Items from your backpack at a guild trader for you, priced from your price add-on/library. You see every stack, price and fee first, and nothing is listed until you say yes.

## Dependencies

Requires **LibAPH** (shared helper library, hard dependency) and **LibPrice** (fallback prices for Auto List, hard dependency).

Optionals for additional features:
- **LibAddonMenu-2.0:** required for the PC Settings Menu.
- **LibHarvensAddonSettings:** required for the Console Settings Menu.
- **Tamriel Trade Centre:** prices for Auto List at guild traders (PC).
- **LibEsoHubPrices:** prices for Auto List at guild traders (PC).
- **TSC Price Fetcher 2:** prices for Auto List at guild traders (console).
- **LibHistoire:** your guilds' sales as fallback prices for Auto List.

Without the settings libraries, Auto List still works with the settings you have.

## What it does

On a guild trader's sell screen, **Auto List** lists your backpack at the average price from your price add-on: Tamriel Trade Centre or LibEsoHubPrices on PC, TSC Price Fetcher 2 on console. On PC, **Prices from** picks the source and **Price data** picks sale or listing averages. You see every stack, its price and the fees before anything is listed.

When your price add-on has no price for an item, Auto List tries LibPrice, then your guilds' sales from the last 30 days in LibHistoire, then the merchant price plus **Merchant price markup (%)** (100% by default). A yellow line in the confirmation says how many stacks used a fallback and where their prices came from.

- The most valuable stacks go first, as far as your free slots and gold for fees allow. Fees you can't pay turn red.
- **Lowest listing price (gold)** skips stacks worth less than that (1,000 by default; 0 lists everything).
- Locked items, items that can't be sold and items with no price stay in your bag.
- To skip an item, right-click it on the Sell tab and pick **Skip in Auto List** (PC), or click the right stick on it with a controller. Do it again to include it. **Clear skipped items** empties the list.
- It stops when the slots run out, a fee can't be paid, the store closes or you switch guilds, then tells you what it listed.
- Untick **Offer Auto List at guild traders** to hide the key.

## Slash Commands

- /aphbroker: opens the settings (PC, with LibAddonMenu-2.0).

**Console Testing Notes:** This addon was developed and tested on **PC / Steam Deck** (using Force Console Flow for console testing).

## License

Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md.

This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

## Credits

I would like to thank the following, for providing resources and their awesome projects:

- ESOUI Wiki
- @sirinsidiator
- @Flat-Badger-1971
- @Baertram (Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")
- @sirinsidiator & @Seerah (LibAddonMenu-2.0)
- @Harven & @votan (LibHarvensAddonSettings)
- @cyxui (Tamriel Trade Centre)
- @Solinur (LibEsoHubPrices)
- BesideMyself & SavageTSC (TSC Price Fetcher 2)
- @ziggr & @Sharlikran (LibPrice)
- @sirinsidiator (LibHistoire)

Requested By:
- @AHB182
- @HeyIt'sAmber

Testers & Suggestions:
- @Drakius192
- @AHB182
- @HeyIt'sAmber

Check out my other addons/projects:
- Auto Lua Memory Cleaner
- Permanent Memento
- Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater (Linux, macOS, SteamDeck, & Windows)
- APH Search
- APH-On Manager
- APH Profiler
- APH FPS Graph
- APH CodeRunner
- Character Bound Item Hider
- One APH a Time
- ALC Benchmark
- LibAPH

## Bug Reports

If you encounter any issues, please submit a report on ESOUI

For feature requests, please submit them on ESOUI
