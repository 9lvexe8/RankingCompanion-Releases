# BnS Companion

BnS Companion for Windows tracks Blade & Soul Live accounts, rankings, expected Hongmoon Coin, tokens, gold, weekly rewards and dungeon loot. Your library stays on your PC.

**[Download Companion 2.0.0](https://github.com/9lvexe8/RankingCompanion-Releases/releases/download/v2.0.0/Ranking-Companion-Setup-2.0.0.exe)** · [Release notes and checksum](https://github.com/9lvexe8/RankingCompanion-Releases/releases/tag/v2.0.0)

## Moving from 1.5.20

Choose **Update** when the prompt appears. To check immediately, use **Check for updates** from the 1.5.20 tray menu or **Setup & data**. If you chose **Later** or turned off automatic checks, you can still check manually.

Companion backs up your rankings and copies supported local accounts, characters, balances, token inventories, portraits, rankings and dungeon history into the Rust version. It keeps your original 1.x library and startup preference. No manual export, separate importer or Rust installation is needed.

You can keep Live open when your game components match. Windows may request administrator approval. If setup asks you to close Live, exit all clients and retry. Keep your existing library in place if an update is interrupted.

Google Sheets syncing has been retired. Existing online documents are unchanged.

## First install

1. Close Live and run **Ranking-Companion-Setup-2.0.0.exe**. Choose the Live game folder if prompted. For a manual upgrade, first use **Exit companion** in the tray and keep your existing installation folder.
2. Open Companion and enter the world on one character per account. Let the ranking scan finish. Larger rosters, server delays and area changes can extend a scan.
3. Visit each character once to record normal inventory and gold. Automatic reading keeps the active character current. Inactive characters keep their last saved values.

## What to check

- **Overview** shows NA/EU patch highlights, event rewards, Battle Pass levels, dungeon and equipment changes, and season dates. Korean updates stay under **Regions**.
- **Accounts** opens each roster with individual rankings and balances. Matching names on different verified accounts and regions stay separate. Incomplete weekly evidence can leave qualification unknown.
- **Tokens** tracks Venture, Brilliant Venture and Sparkling Venture Tokens in normal character inventories. Storage, mail, unclaimed shop items and existing HMC balances are excluded. Companion never spends your tokens.
- **Dungeons** records supported clears. Select a recent clear and open **Pickups** to see personal pouch items, solo quest rewards and party awards. When a dungeon uses auctions, stay until they finish. Some partial results lack an item quantity, recipient or bid. Missing evidence stays unknown.
- **Dragon Pulse** requires confirmation for Auto F each session. If Live runs with administrator access, Companion needs matching access for Auto F.

## Dungeon coverage

Namdo Shrine, Hall of Trials and Substratum track Stage 5 and Stage 6 separately. Brood Chamber and supported solo dungeons also have automatic clear tracking. Shrouded Ajanara and Spectral Shrine keep Easy, Normal and Hard separate. A clear can be recorded without a drop. Where available, open the original loot list before collecting items.

## Updates and compatibility

Companion 2.0.0 supports both verified **NA/EU Live 5.49.10703.30** builds. NEO is unsupported. The four game components are unchanged from 1.5.20. A future game patch may require a new verified component bundle. Component installation waits for Live to close.

The updater verifies the publisher signature on the listing, the installer size and its SHA-256 before starting setup. The installer itself is unsigned in Windows. Use the official release link above. Update checks do not upload your accounts, characters or rankings.

This repository contains installers, update information and documentation. The source code is private. BnS Companion is an independent community project unaffiliated with the game's publisher.
