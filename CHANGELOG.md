# Changelog

## 0.1.4

- **The header shows the PR7-HW mark alone**, at the left where the word PARAGON was: PARAGON is off every family app's header (the owner's choice). The window's title, the installer and the app's name are unchanged.

## 0.1.3

- **Check for Updates works when GitHub is asked too often.** GitHub answers its update address only 60 times an hour per internet connection, and every family app and PR7-U count against the same 60 (PR7-U asks for all of them at once), so checks stopped at "GitHub couldn’t be reached (rate limit exceeded)". When GitHub says no, the newest release is now read from GitHub's web pages instead (its page, its files list and the notes from its CHANGELOG.md), which that limit doesn't cover; after a "rate limit" answer the pages are used straight away until GitHub resets. A download whose size the pages don't give is checked against its own length, so a broken one is still never run.

## 0.1.2

- The family list (`family.py`) knows the newest Paragon app: PR7-H (batch renamer and media manager),
  so links between the apps and the PR7-U offer find it.

## 0.1.1

- The family list (`family.py`) knows the three newest Paragon apps: PR7-HW (hardware information), PR7-BK
  (backups) and PR7-TM (terminal), so links between the apps and the PR7-U offer find them.

## 0.1.0

- First release: hardware information, the way HWiNFO and CPU-Z show it.
- System Summary: CPU (caches, instruction sets), motherboard, BIOS, TPM, memory modules, graphics (real video
  memory), monitors, drives with health and temperature, Windows, network.
- Details tree with every device's properties, drive health (S.M.A.R.T.) as administrator.
- Sensors with Current / Min / Max / Average and two-minute graphs; GPU counters, nvidia-smi, drive temperatures,
  ACPI thermal zones; Reset Min / Max, Log to CSV.
- Report, Copy, As Admin, Options; OBSIDIAN and AURORA finishes; Check for Updates.
