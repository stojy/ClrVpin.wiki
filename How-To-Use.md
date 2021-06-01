### TL&DR
- Workflow is essentially the same as [ClrMamePro](https://mamedev.emulab.it/clrmamepro/), albiet it hopefully a little easier to use.
- Hover over the controls to get some nifty help.
- Leave 'Trainer Wheels' on (in settings screen) to ensure no files are changed.

### Instructions - Step-By-Step
1. Install the latest version from the [releases](https://github.com/stojy/ClrVpin/releases) page.
1. Run the application via the Start Menu short cut.<br/>
   <img src=https://github.com/stojy/ClrVpin/blob/master/docs/screenshots/home.png width=300/>
1. Update your settings..
   1. Specify the required folders.  Note, the 'Auto Assign' button will update the front end media folders to the default locations.
   1. 'Trainer Wheels' is on by default, this ensures no files will be modified on your system.  Be sure to turn off this feature when you're ready to take the plunge.
   <img src=https://github.com/stojy/ClrVpin/blob/master/docs/screenshots/settings-highlighted.png width=500/>
1. Back to the home page (the settings are saved automatically).
1. Select Scanner (big green button) and configure the scanner as required.  It should be self evident, but if in doubt hover the mouse over the checkboxes to get some help.
1. Select 'Start' and cross your fingers (just kidding).
1. Review the output windows..
   1. Results - shows tables which have been flagged as bad
      1. Use the filter options (text search, content, and criteria) to find any specific table content you wna to review.
      1. Expand the table to inspect any issues.
      1. Right click the issues to get some nifty context features.. open file, show in explorer, copy path, etc.
      <img src=https://github.com/stojy/ClrVpin/blob/master/docs/screenshots/scanner-results.png width=500/>
   1. Explorer - all tables.
      1. Lists ALL of the tables referenced in your front end database.
      2. Links to the IPDB entry if either entries exist in the DB..
         1. IpdbId - used by [PinballY](https://github.com/mjrgh/PinballY)
         1. IpdbNr - used by [PinballX](https://forums.gameex.com/forums/files/file/527-pinballx/)
      1. Tables that are identified..
         1. ✔️ = table is completely clean (valid).
         2. ❗ = table needs some TLC (aka fixing).
      1. Open media files (uses your default applicaiton)
      <img src=https://github.com/stojy/ClrVpin/blob/master/docs/screenshots/scanner-explorer.png width=1200/>
   1. Statistics
      1. If you're super keen.. review the breakdown of each criteria checked cross referenced by each content type.
      1. If not.. jump to the bottom and look at the totals..
         1. Totals - self explanatory (I hope)
         1. Valid Files..
            1. "<number of files> (<size of files>)".
            1. Collection: you'll want to get this number up to 100%.  Good luck!!
         1. Fixed and Fixable Files - a quick summary of what's been fixed (or would of been fixed if 'Trainer Wheels' was enabled)
         1. Time taken - nope, it's not broken.. it really was that quick!!
      <img src=https://github.com/stojy/ClrVpin/blob/master/docs/screenshots/scanner-statistics.png width=300/>
   1. Logs
      1. Mostly for debugging and the super keen.. you can inspect exactly what happened.
      <img src=https://github.com/stojy/ClrVpin/blob/master/docs/screenshots/scanner-logs.png width=1500/>

