[CENTER][SIZE="5"][B]APH-Broker (Guild Trader Auto List)[/B][/SIZE][/CENTER]

[CENTER][I]Lists Items from your backpack at a guild trader for you, priced from your price add-on/library. You see every stack, price and fee first, and nothing is listed until you say yes.[/I][/CENTER]

[SIZE="4"][B]Dependencies[/B][/SIZE]
[LIST]
[*] [url="https://www.esoui.com/downloads/info4917-LibAPH.html"][COLOR="#FF69B4"]LibAPH[/COLOR][/url] [COLOR="Gray"][i](Required Unified helpers shared with my addons)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info2204-LibPrice.html"][COLOR="#FF69B4"]LibPrice[/COLOR][/url] [COLOR="Gray"][i](Required Fallback prices for Auto List)[/i][/COLOR]
[/LIST]
Optionals for additional features:
[LIST]
[*] [url="https://www.esoui.com/downloads/info7-LibAddonMenu-2.0.html"][COLOR="#FF69B4"]LibAddonMenu-2.0[/COLOR][/url] [COLOR="Gray"][i](Required for the PC Settings Menu)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info584-LibHarvensAddonSettings.html"][COLOR="#FF69B4"]LibHarvensAddonSettings[/COLOR][/url] [COLOR="Gray"][i](Required for the Console Settings Menu)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info1245-TamrielTradeCentre.html"][COLOR="#FF69B4"]Tamriel Trade Centre[/COLOR][/url] [COLOR="Gray"][i](Prices for Auto List at guild traders, PC)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info4095.html"][COLOR="#FF69B4"]LibEsoHubPrices[/COLOR][/url] [COLOR="Gray"][i](Prices for Auto List at guild traders, PC)[/i][/COLOR]
[*] [COLOR="#FF69B4"]TSC Price Fetcher 2[/COLOR] [COLOR="Gray"][i](Prices for Auto List at guild traders, console)[/i][/COLOR]
[*] [url="https://www.esoui.com/downloads/info2817-LibHistoire-GuildHistory.html"][COLOR="#FF69B4"]LibHistoire[/COLOR][/url] [COLOR="Gray"][i](Your guilds' sales as fallback prices for Auto List)[/i][/COLOR]
[/LIST]

Without the settings libraries, Auto List still works with the settings you have.

[SIZE="4"][B]What it does[/B][/SIZE]
On a guild trader's sell screen, [B]Auto List[/B] lists your backpack at the average price from your price add-on: Tamriel Trade Centre or LibEsoHubPrices on PC, TSC Price Fetcher 2 on console. On PC, [B]Prices from[/B] picks the source and [B]Price data[/B] picks sale or listing averages. You see every stack, its price and the fees before anything is listed.

When your price add-on has no price for an item, Auto List tries LibPrice, then your guilds' sales from the last 30 days in LibHistoire, then the merchant price plus [B]Merchant price markup (%)[/B] (100% by default). A yellow line in the confirmation says how many stacks used a fallback and where their prices came from.
[LIST]
[*]The most valuable stacks go first, as far as your free slots and gold for fees allow. Fees you can't pay turn red.
[*][B]Lowest listing price (gold)[/B] skips stacks worth less than that (1,000 by default; 0 lists everything).
[*]Locked items, items that can't be sold and items with no price stay in your bag.
[*]To skip an item, right-click it on the Sell tab and pick [B]Skip in Auto List[/B] [COLOR="Gray"][i](PC)[/i][/COLOR], or click the right stick on it with a controller. Do it again to include it. [B]Clear skipped items[/B] empties the list.
[*]It stops when the slots run out, a fee can't be paid, the store closes or you switch guilds, then tells you what it listed.
[*]Untick [B]Offer Auto List at guild traders[/B] to hide the key.
[/LIST]

[SIZE="4"][B]Slash Commands[/B][/SIZE]
[LIST]
[*]/aphbroker: opens the settings [COLOR="Gray"][i](PC, with LibAddonMenu-2.0)[/i][/COLOR].
[/LIST]

[center]
[b][COLOR="Orange"]⚠️ CONSOLE TESTING NOTES ⚠️[/COLOR][/b]
This addon was developed and tested on [b][COLOR="#FF69B4"]PC / Steam Deck[/COLOR][/b] [COLOR="Gray"][i](using Force Console Flow for console testing)[/i][/COLOR].

[SIZE="4"][B]License[/B][/SIZE]
Copyright © 2026 @APHONlC. All rights reserved. See LICENSE.md.

This add-on is not created by, affiliated with, or sponsored by ZeniMax Media Inc. or its affiliates. The Elder Scrolls® and related logos are registered trademarks or trademarks of ZeniMax Media Inc. in the United States and/or other countries. All rights reserved.

For permissions or inquiries, contact @APHONlC on ESOUI.

[SIZE="5"][COLOR="Red"]Credits[/COLOR][/SIZE]
[b][COLOR="Orange"]I would like to thank the following:[/COLOR][/b]
[COLOR="Gray"][i](For providing resources and their awesome projects)[/i][/COLOR]
[url="https://wiki.esoui.com/Main_Page"][color=#fa9c1b]ESOUI Wiki[/color][/url]
[url="https://github.com/esoui/esoui"][color=#fa9c1b]@sirinsidiator[/color][/url]
[url="https://www.esoui.com/downloads/info4074-ESOluaAPIintellisenseforVisualStudioCode.html"][color=#fa9c1b]@Flat-Badger-1971[/color][/url]
[url="https://www.esoui.com/downloads/info2601.html"][color=#fa9c1b]@Baertram[/color][/url][COLOR="Gray"][i](Mer Torchbug - Fixed and Improved "Variable inspector/Scripts/Events/and more")[/i][/COLOR]
[url="https://www.esoui.com/downloads/info7.html"][color=#fa9c1b]@sirinsidiator & @Seerah[/color][/url][COLOR="Gray"][i](LibAddonMenu-2.0)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info584.html"][color=#fa9c1b]@Harven & @votan[/color][/url][COLOR="Gray"][i](LibHarvensAddonSettings)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info1245.html"][color=#fa9c1b]@cyxui[/color][/url][COLOR="Gray"][i](Tamriel Trade Centre)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info4095.html"][color=#fa9c1b]@Solinur[/color][/url][COLOR="Gray"][i](LibEsoHubPrices)[/i][/COLOR]
[color=#fa9c1b]BesideMyself & SavageTSC[/color][COLOR="Gray"][i](TSC Price Fetcher 2)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info2204.html"][color=#fa9c1b]@ziggr & @Sharlikran[/color][/url][COLOR="Gray"][i](LibPrice)[/i][/COLOR]
[url="https://www.esoui.com/downloads/info2817.html"][color=#fa9c1b]@sirinsidiator[/color][/url][COLOR="Gray"][i](LibHistoire)[/i][/COLOR]

[b][COLOR="Orange"]Requested By:[/COLOR][/b]
[color="#FF69B4"]@AHB182[/color]
[color="#FF69B4"]@HeyIt'sAmber[/color]

[b][COLOR="Orange"]Testers & Suggestions:[/COLOR][/b]
[color="#FF69B4"]@Drakius192[/color]
[color="#FF69B4"]@AHB182[/color]
[color="#FF69B4"]@HeyIt'sAmber[/color]

[b][color=#9CD04C]Check out my other addons/projects:[/color][/b]

[url="https://www.esoui.com/downloads/fileinfo.php?id=4388#info"][color=#fa9c1b]Auto Lua Memory Cleaner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4116#info"][color=#fa9c1b]Permanent Memento[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=3249#info"][color=#fa9c1b]Tamriel Trade Center, HarvestMap, ESO-Hub, ESOUI Auto-Updater[/color][/url] [COLOR="Gray"][i](Linux, macOS, SteamDeck, & Windows)[/i][/COLOR]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4965#info"][color=#fa9c1b]APH Search[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4964#info"][color=#fa9c1b]APH-On Manager[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4963#info"][color=#fa9c1b]APH Profiler[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4962#info"][color=#fa9c1b]APH FPS Graph[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4961#info"][color=#fa9c1b]APH CodeRunner[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4922#info"][color=#fa9c1b]Character Bound Item Hider[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4923#info"][color=#fa9c1b]One APH a Time[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4960#info"][color=#fa9c1b]ALC Benchmark[/color][/url]
[url="https://www.esoui.com/downloads/fileinfo.php?id=4917#info"][color=#fa9c1b]LibAPH[/color][/url]

[b][color=#ff3300][SIZE="4"]BUG REPORTS[/SIZE][/color][/b]
If you encounter any issues, please submit a report [url="https://www.esoui.com/portal.php?id=360&a=listbugs"]here[/url]
For feature requests, please submit them [url="https://www.esoui.com/portal.php?id=360&a=listfeatures"]here[/url]
[/center]