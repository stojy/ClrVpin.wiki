# Why, What, How
## Why
I got tired of spending countless hours maintaining the assorted Visual Pinball file collections (front end media, tables, backglasses, etc) every other week. What I really wanted was a [ClrMamePro](https://mamedev.emulab.it/clrmamepro/) equivalent for Visual Pinball where these tasks can be automated.

Which gave rise to this project.. [ClrVpin](https://github.com/stojy/ClrVpin).

## What
- A fast lightweight desktop application using WPF, written in c# targetting the latest .net framework (v5).
- Designed (and tested) for
  - .net5 on Win10, but in theory it will work against other flavours of Windows and even Linux if that's your thing.
  - [PinballY](https://github.com/mjrgh/PinballY) using the [PinballX](https://forums.gameex.com/forums/files/file/527-pinballx/) database file(s), but in theory will work against PinballY's native database file(s) too.

## How
Mapping out the manual workflows involved in maintaining the VP collectiona and then automating them.

# ClrMamePro
## Simlarities
- Workflow
  1. Run Scannner - confirm your collection is 'clean' (based on user preferences)
  1. Run Rebuilder - import new files.
  1. Re-run Scanner - remove any potential duplicate files from previous rebuilder stage (based on user preferences).
- Windows
  1. Statistics
  1. Results (scanner only) - with right click context menus
  1. Logging

## Differences
- The 'source of truth' is YOUR OWN front end database(s) (e.g. from [PinballX](https://forums.gameex.com/forums/files/file/527-pinballx/)). This is primarily because unlike Mame (and the various media frontend collections), there are no agreed '.dat' files that can be used.

  --> That said, it's worth noting this may be enhanced to (somehow) include the [google sheets](https://docs.google.com/spreadsheets/d/18edFWq2--Yw8iRX_ou3cGeQ3pAJ6zM0kWHYFWZW1fWg/edit#gid=1238562238) file in the near future (refer [Roadmap](https://github.com/stojy/ClrVpin/wiki/Roadmap))
- Windows
  1. Material UI and dark theme
  1. Explorer - to explorer your collection
  1. Settings - additional Virtual Pinball specific settings


