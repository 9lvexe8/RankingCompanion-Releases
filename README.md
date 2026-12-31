# BnS Companion

BnS Companion for Windows tracks Blade & Soul Live accounts, rankings, expected Hongmoon Coin, tokens, gold, weekly rewards and dungeon loot. Your library stays on your PC.

**[Download Companion 2.0.7](https://github.com/9lvexe8/RankingCompanion-Releases/releases/download/v2.0.7/Ranking-Companion-Setup-2.0.7.exe)** · [Release notes and checksum](https://github.com/9lvexe8/RankingCompanion-Releases/releases/tag/v2.0.7)

## What changed in 2.0.7

**Install 2.0.7 once using Update & restart.** Earlier versions still need your approval for this update. If your version has no updater, exit Companion and run the installer in your existing folder.

### Future app updates

With automatic updates enabled, Companion can install verified releases from the tray, including after Windows sign-in if you already use that option. All Blade & Soul Live clients must be closed.

With the dashboard open, Companion waits for a minute of inactivity and shows a 30-second countdown. Choose **Later** to postpone that version for 24 hours.

### Your controls

Manage **Install app updates automatically** in **Setup & data → App updates**. If you turned off automatic checks, that preference stays off. Windows may still ask for administrator approval.

If an automatic installation fails, Companion avoids repeating the same installation in a loop. Open **App updates** to review the issue and retry manually.

## Automatic collector repair

If **Game compatibility** shows **0 of 4 collectors match** after an upgrade, Companion can update recognized older collectors in the connected Live 10703 folder. You do not need a separate repair download.

Open your local library and make sure **Read automatically** is on in **Game connection**. Leave Companion running and close every Blade & Soul Live client. To turn this feature on or off, go to **Setup & data → Game compatibility → Update collectors automatically when Live is closed**. Manual reading leaves the collectors unchanged.

Companion verifies the files, backs up the originals and uses its bundled copies to update the four collectors and dungeon list as needed. It leaves the game executable, loader, settings and account data alone.

### Check the result

Open **Game compatibility → Check files**. Look for **4 of 4 collectors match** and **Matches** beside **Dungeon approval**. If Companion does not recognize the files, it leaves them in place. Check the connected folder under **Game connection** and follow the message on the compatibility page. **Choose client** only checks a file once and never switches the repair target.

## Drag and drop accounts

Drag an account in the left sidebar to the highlighted line. Hold over **Show more** to reveal hidden rows or near the edge of the list to scroll. Press **Esc** to cancel. A click still opens the account.

Companion saves your order automatically and shows it on the **Accounts** page. The **Up** and **Down** buttons are still available. When a search or folder shows only some accounts, moving one leaves the hidden accounts in their existing positions.

## Updating to 2.0.7

- **2.0.0 through 2.0.6** — Open **Setup & data → App updates → Check for updates**, then choose **Update & restart**.
- **1.2.0 through 1.5.20** — Choose **Check for updates** in the tray menu or **Setup & data**, then select **2.0.7**. Close all Live clients first if you are on **1.5.17 or earlier**.
- **1.0.0 and 1.1 previews 12–15** — Exit Companion from the tray, close Live and run the installer linked above in the existing installation folder.

If an older setup stopped, close the old installer and check for updates again. You can skip intermediate versions. If you saw **code 3** on exFAT, keep your installation and saved data in place. You can leave the drive format as it is.

If you saw **“Insights history could not be verified”** or **code 7**, retry under your usual Windows account. Keep your library and backups in place.

### How Insights recovery works

Setup keeps a verified 2.0 library in use. When importing older data, it checks the original Insights journal first. If an interrupted save left extra blank bytes at the end, setup can recover a fully verified journal. Otherwise it looks for a verified backup for the same accounts. Check the recovery notice for the last verified date. A backup may lack more recent records.

If no matching history can be verified, setup keeps the original, saves a separate local copy and imports the rest of your verified library. New scans can save normally. Unverified older records stay out of Insights. Setup still stops if it cannot preserve the original or verify required library data. Keep the complete journal if it exceeds the 256 MiB limit.

To restore missing records, choose **Review** in the notice or open **Setup & data → Backups & recovery → Backup & import → Reward history → Review backup**. Select a good original **Insights/journal.json**, review the counts and choose **Add missing history**. This also works if you shortened a journal during an earlier update. Newer records and settings stay in place.

## Moving from 1.x

Companion backs up your rankings and copies supported local accounts, characters, balances, token inventories, portraits, rankings and dungeon history into the Rust version. It keeps your original 1.x library and startup preference. No manual export, separate importer or Rust installation is needed.

On 1.5.18 and later, you can keep Live open when your game components match. Windows may request administrator approval. If setup asks you to close Live, exit all clients and retry. Keep your existing library in place if an update is interrupted.

Google Sheets syncing has been retired. Existing online documents are unchanged.

## First install

1. Close Live and run **Ranking-Companion-Setup-2.0.7.exe**. Use **Game connection** to connect the Live folder containing your existing collectors. For a manual upgrade, first use **Exit companion** in the tray and keep your existing installation folder.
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

Companion 2.0.7 supports both verified **NA/EU Live 5.49.10703.30** builds. NEO is unsupported. The four game components are unchanged from 1.5.20. A future game patch may require a new verified component bundle. Automatic repair waits for every Live client to close. It requires an existing, recognized collector installation and does not install a missing loader.

The updater verifies the publisher signature on the listing, the installer size and its SHA-256 before starting setup. The installer itself is unsigned in Windows. Use the official release link above. Update checks do not upload your accounts, characters or rankings.

This repository contains installers, update information and documentation. The source code is private. BnS Companion is an independent community project unaffiliated with the game's publisher.
