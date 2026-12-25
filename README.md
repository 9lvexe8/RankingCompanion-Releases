# BnS Companion

Windows companion for Blade & Soul Live with separate account rosters, background class rankings, expected Hongmoon Coin, history, weekly/season rewards, tokens, gold and a Dungeon Journal.

**[Download the latest installer](https://github.com/9lvexe8/RankingCompanion-Releases/releases/latest)** · [1.5.20 patch notes](https://github.com/9lvexe8/RankingCompanion-Releases/releases/tag/v1.5.20)

## Install or upgrade

**Updating from 1.5.19?** You can leave Live open with matching game components. Choose **Update** when Companion prompts you. For a first install or if setup asks, close all Live clients.

- **Built-in updater** · Choose **Check for updates** in the tray menu or **Setup & data**, then select **Update**. Companion reopens after installation.
- **Manual install** · Exit Companion from the tray and run **Ranking-Companion-Setup-1.5.20.exe** in your existing installation folder.
- **Game compatibility** · If you see “Waiting for support”, choose **Check game compatibility** or allow up to 15 minutes for the next check with automatic component updates enabled.

Setup finds a single supported Live installation automatically. If you have multiple or custom installations, select the game folder when prompted. Enter the world on one character per account. Companion discovers characters and accounts automatically and collects rankings with F11 closed.

No manual character lists or Google connection are required. Existing accounts, rankings, rewards, history and preferences stay on your PC. Google Sheets is optional.

## Christmas in the Realm

Merry Christmas and Happy New Year! Through January 22, 2027, Christmas animations keep playing when you switch apps. Minimize Companion or send it to the tray to pause them. Open **Setup & data → Atmosphere** to turn the Christmas theme, frosted glass or motion on or off separately. Companion respects Windows animation settings. The Christmas theme ends automatically on January 23, local time.

## Overview and accounts

**Overview** shows the NA/EU patch highlights, events, Battle Pass, dungeon and gear changes. Check the season dates and weekly rewards for each of the seven ranking boards. Calendar estimates are marked separately. Korean updates stay in **Regions**.

All 20 Battle Pass levels show icons for both reward tracks. Expand **More Dragon Express offers** for the rest of the shop. Hover over the Chwiran symbol or five-crystal bundle for details about the artwork.

Expand **Accounts** and select an account by its full name to see its characters, rankings and balances. The separate Characters shortcut has been removed.

## Rankings and storage

The current character gets priority. Each client shows its own progress. For example, **7/7 ready · Account 7/40** means all seven known rankings for that character have refreshed while the account scan continues. Hover over a client for details. Missing pages leave previously saved ranks intact.

Companion cleans up old installer files in the background and preserves pre-update exports and logs. The Dungeon journal keeps the latest 10 automatic backups made from 1.5.16 onward. Earlier backups and manual exports stay in place.

## Venture Tokens

The **Tokens** page tracks Venture, Brilliant Venture and Sparkling Venture Tokens in normal character inventories, with separate account totals and normal/Premium HMC values.

Enter the world on each character once to record their tokens. Counts refresh while that character is logged in. Inactive characters retain their last recorded counts and observation time. Loading inventories do not replace saved counts with temporary zeros. Unread counts and unconfirmed membership remain **Unknown**.

Storage, mail, unclaimed shop items and existing HMC balances are not included. Tokens are never used automatically.

## Gold and account groups

Gold, silver and copper appear beside each character in Cards and Compact list, with a separate saved total for each account. Enter each character once to record their balance. Inactive characters retain their last observation.

Use **Manage accounts** to create, rename and reorder custom groups and assign accounts. Each account's data stays separate. Verified accounts show NA / EU labels. The same account used in both regions is tracked separately, and matching character names do not mix their rankings or inventories. Existing account names and groups are preserved when their region is verified.

## Dungeon Journal

**Recent clears** counts each item type once, including the item pictured. Hover over a clear for the full list. Recipient names and quantities come from confirmed awards.

**Live patch 10703** · The collector read zone and quota data, and saved runs passed replay tests. A new clear and loot pickup still need confirmation on this patch.

Namdo Shrine, Hall of Trials and Substratum keep separate Stage 5 and Stage 6 records. Brood Chamber and supported solo dungeons also have automatic clear tracking.

Circle of Sundering tracks the four-boss journey through Yonkai, Juwol, Dochun and Master Hong. The catalogue includes all eight normal/Awakened collectible portrait items. Shrouded Ajanara and Spectral Shrine keep Easy, Normal and Hard separate. Ephemeral Snowflower Garden is a KR-only reward preview. NA/EU capture is not enabled.

Boss defeats can count without drops. Solo dungeons use ordinary boss loot windows, not auctions. Observed percentages use complete original results for each loot source, including explicit empty results. Missing evidence remains Unknown. Open the original boss loot list before collecting it when loot is present. Quest rewards are separate.

Shared-loot records show captured quantities and recipients. Stay until auctions finish where a dungeon uses auctions. Partial captures may have missing drops or recipients. Reference and assumed rates are labelled, and rare-drop outlooks are estimates, not guarantees.

Version 1.5.12 repairs an older-journal migration that could pause imports. Existing captured clears with sufficient completion evidence recover automatically without deleting saved runs or logs.

## Updates

From 1.3.1, automatic checks run shortly after launch and every 30 minutes. A new version opens a prompt with patch notes and an **Update / Later** choice, and a prominent notice stays at the top left. **Later** postpones the prompt for 24 hours. If you disable automatic checks, **Check for updates** remains available in Setup & data and the tray menu.

From 1.5.11, the updater distinguishes Companion-only updates from updates that replace game components. Compatible Companion-only updates can leave Live running. Component updates require it to close. The installer checks this independently and never force-closes Live.

From 1.2.2, automatic game-component updates can download a matching verified release and install it after all Live clients close. This option can be disabled in **Setup & data**. Unknown game builds wait for validated support. The app does not force old plugins to load.

Release information is signed, and the installer size and SHA-256 are checked before it runs. The Windows installer itself is not Authenticode-signed.

## Compatibility

- Companion 1.5.20 supports **NA/EU Live 5.49.10703.30**. NEO is not supported.
- Full scans can take several minutes depending on roster size, server replies and area changes.
- Weekly qualification requires confirmed current-week evidence and remains **Unknown** otherwise. A season rank alone does not prove participation.
- Capture coverage varies by dungeon, difficulty and loot source. Unverified or incomplete loot evidence remains Unknown instead of being treated as zero.

This repository contains public installers, update information and documentation only. Source code remains private. No account keys, saved rankings or Google credentials are distributed. Update checks do not upload your characters or account data.

BnS Companion is an independent project, not an official Blade & Soul application.
