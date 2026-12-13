# BnS Companion

Windows companion for Blade & Soul Live: separate account rosters, background class rankings, expected Hongmoon Coin, history, weekly/season rewards, tokens, gold and a Dungeon Journal.

**[Download the latest installer](https://github.com/9lvexe8/RankingCompanion-Releases/releases/latest)** · [1.5.12 patch notes](https://github.com/9lvexe8/RankingCompanion-Releases/releases/tag/v1.5.12)

## Install or upgrade

1. Exit BnS Companion through its tray menu. Updating from public 1.5.11 or earlier to 1.5.12 also requires all Live clients to close for the new solo-dungeon collector. Matching R3-R6 test installations can keep Live open.
2. Run the installer and keep the offered setup/reopen option checked.
3. Setup finds a single supported Live installation automatically. Multiple or custom installations may require selecting the game folder once.
4. Enter the world on one character per account. Characters and accounts are discovered automatically, and rankings are collected with F11 closed.

No manual character lists or Google connection are required. Existing accounts, rankings, rewards, history and preferences stay on your PC. Google Sheets is optional.

## Venture Tokens

The **Tokens** page tracks Venture, Brilliant Venture and Sparkling Venture Tokens in normal character inventories, with separate account totals and normal/Premium HMC values.

Enter the world on each character once to record their tokens. Counts refresh while that character is logged in; inactive characters retain their last recorded counts and observation time. Loading inventories do not replace saved counts with temporary zeros. Unread counts and unconfirmed membership remain **Unknown**.

Storage, mail, unclaimed shop items and existing HMC balances are not included. Tokens are never used automatically.

## Gold and account groups

Gold, silver and copper appear beside each character in Cards and Compact list, with a separate saved total for each account. Enter each character once to record their balance; inactive characters retain their last observation.

Use **Manage accounts** to create, rename and reorder custom groups and assign accounts. Each account's data stays separate. Verified accounts show NA / EU labels. The same account used in both regions is tracked separately, and matching character names do not mix their rankings or inventories. Existing account names and groups are preserved when their region is verified.

## Dungeon Journal

Namdo Shrine, Hall of Trials and Substratum keep separate Stage 5 and Stage 6 records; Brood Chamber and supported solo dungeons also have automatic clear tracking.

Circle of Sundering tracks the four-boss journey through Yonkai, Juwol, Dochun and Master Hong. The catalogue includes all eight normal/Awakened collectible portrait items. Shrouded Ajanara and Spectral Shrine keep Easy, Normal and Hard separate. Ephemeral Snowflower Garden is a KR-only reward preview; NA/EU capture is not enabled.

Boss defeats can count without drops. Solo dungeons use ordinary boss loot windows, not auctions. Observed percentages use complete original results for each loot source, including explicit empty results; missing evidence remains Unknown. Open the original boss loot list before collecting it when loot is present. Quest rewards are separate.

Shared-loot records show captured quantities and recipients. Stay until auctions finish where a dungeon uses auctions. Partial captures may have missing drops or recipients. Reference and assumed rates are labelled, and rare-drop outlooks are estimates, not guarantees.

Version 1.5.12 repairs an older-journal migration that could pause imports. Existing captured clears with sufficient completion evidence recover automatically without deleting saved runs or logs.

## Updates

From 1.3.1, automatic checks run shortly after launch and every 30 minutes. A new version opens a prompt with patch notes and an **Update / Later** choice, and a prominent notice stays at the top left. **Later** postpones the prompt for 24 hours. Automatic checks can be disabled; manual **Check for updates** remains available in Setup & data and the tray menu.

From 1.5.11, the updater distinguishes Companion-only updates from updates that replace game components. Compatible Companion-only updates can leave Live running; component updates require it to close. The installer checks this independently and never force-closes Live.

From 1.2.2, automatic game-component updates can download a matching verified release and install it after all Live clients close. This option can be disabled in **Setup & data**. Unknown game builds wait for validated support; the app does not force old plugins to load.

Release information is signed, and the installer size and SHA-256 are checked before it runs. The Windows installer itself is not Authenticode-signed.

## Compatibility

- Current supported game: **Live 5.49.10702.18**. NEO is not supported.
- Full scans can take several minutes depending on roster size, server replies and area changes.
- Weekly qualification requires confirmed current-week evidence and remains **Unknown** otherwise. A season rank alone does not prove participation.
- Capture coverage varies by dungeon, difficulty and loot source. Unverified or incomplete loot evidence remains Unknown instead of being treated as zero.

This repository contains public installers, update information and documentation only. Source code remains private. No account keys, saved rankings or Google credentials are distributed. Update checks do not upload your characters or account data.

BnS Companion is an independent project, not an official Blade & Soul application.
