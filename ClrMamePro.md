## Simlarities
- Naming
  1. Scanner - clean collection
  2. Rebuilder - import content to collection
  3. Importer - check for online content
- Workflow
  1. Run Scannner - confirm your collection is 'clean' (based on user preferences)
  1. Run Rebuilder - import new files.
  1. Re-run Scanner - remove any potential duplicate files from previous rebuilder stage (based on user preferences).
- Windows
  1. Statistics
  1. Results (scanner only) - with right click context menus
  1. Logging

## Differences
- ***ClrVpin DOES NOT update the ROMs, i.e. it does not re-creat the ROM management functionality of ClrMamePro***  This is a deliberate decision as their is no need to maintain ROM files when so many Mame related tools already exist.
- The 'source of truth' are NOT dat files containing file checksums.  This would be great if it were, but alas such a thing does not exist in the Visual Pinball world  (yet!).
- Instead the source of truth is two fold..
  1. [PinballY (open source)](https://github.com/mjrgh/PinballY) or [Visual Pinball X (open source)](https://github.com/vpinball/vpinball) database file(s) - automatically maintained as you add/remove/update tables via your pteferref front end application.
  2. [VPS](https://www.facebook.com/VPSheet) database - meticulously maintained (by others) to track online pinball content submissions.
- Windows
  1. Modern material UI framework in dark theme.
  1. Explorer - to explorer your collection
  1. Settings - additional Virtual Pinball specific settings
  1. Importer - navigate online content updates (courtesdy of [VPS](https://www.facebook.com/VPSheet)) to check updated content.
