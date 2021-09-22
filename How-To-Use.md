# TL&DR
- Workflow is intended to be similar to the MAME equivalent tool; [ClrMamePro](https://mamedev.emulab.it/clrmamepro/), albiet it hopefully a little easier to use.
  1. Run Scannner - confirm your collection is 'clean' (based on user preferences)
  1. Run Rebuilder - import new files.
  1. Re-run Scanner - remove any potential duplicate files from previous rebuilder stage (based on user preferences).
- Recommend 'Trainer Wheels' is enabled for steps #2 and #3 above to confirm the proposed changes (via the log window).
- Hover over the controls to get some nifty help.
- **FILES ARE NEVER TRULY DELETED.**  Any files that are renamed, merged, or removed are always copied to the backup folder.

# Typical Use Cases
## Use Case #1 - Merging New Content
- Download your new content into separate folders.  Ideally name the folders to match the content type so ClrVpin will automatically assign the content type when merging (next step), e.g. "launch audio", "backglasses", "tables", etc.
- Run re-builder over each content type (aka folder) to merge the content.  Recommend this is done as a 2 pass..
  - 1st pass: trainer wheel ON to confirm the merging behaviour works as desired.
  - 2nd pass: train wheels OFF to do the actual merge. 
- Run scanner to fix (rename, delete, replace, etc) the merged content.  This can be done for all content types at once, or alternatively be performed one at a time.  Recommend this is done as a 2 pass..
  - 1st pass: trainer wheel ON to confirm the fix behaviour works as desired.
  - 2nd pass: train wheels OFF to do the actual fix.

## Use Case #2 - Renamed Database Table
- After a table (or description) is renamed in the database (e.g. via PinballY edit table information).
- Run scanner to fix (rename) the existing content to match.

## Use Case #3 - Audit Collection
- With trainer wheels ON, run scanner with all relevant content types selected.
- Examine the output windows to review the audit:
  - Statistics: review totals of missing files, percentage missing, etc.
  - Results: using the filter options, review the missing items for each table
  - Explorer: select the icons to open the content (e.g. tables, graphics, video, sounds, etc)

## Use Case #4 - Removing Unused Files
- Run scanner to remove unused files..
  - Unknown files: files that don't match any record in the database
  - Unsupported files: files that match records in the database, but are not needed (e.g. duplicates, backups, etc)

# Step-By-Step

## Installation and Setup
1. Install the latest version from the [releases](https://github.com/stojy/ClrVpin/releases) page.
1. Run the application via the Start Menu short cut.<br/>
   <img src=https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/home.png width=350/>
1. Update your settings..
   1. Specify the required folders.  Note, the 'Auto Assign' button will update the front end media folders to the default locations.
   1. 'Trainer Wheels' is on by default, this ensures no files will be modified on your system.  Be sure to turn off this feature when you're ready to take the plunge.
   <div><a href="https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/settings.png"><img src=https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/settings.png height=600/></div></a>
1. Back to the home page (the settings are saved automatically).

## Scanner
1. Select Scanner (big green button) and configure the scanner as required.  It should be self evident, but if in doubt hover the mouse over the checkboxes to get some help.
   <div><a href="https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/settings.png"><img src=https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/settings.png height=400/></div></a>
1. 'Multiple match preference' is particularly useful to decide the preferred action when you have multiple matching files.  For example, during your first run or after a rebuild.
1. Select 'Start'.  Depending on how many files and how fast your PC is, this typically only takes a few seconds.

## Rebuilder
1. Select Rebuilder and configure the rebuilder as required.  It should be self evident, but if in doubt hover the mouse over the checkboxes to get some help.
   <div><a href="https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/rebuilder/settings.png"><img src=https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/rebuilder/settings.png height=400/></div></a>

1. Select 'Start'.  Depending on how many files and how fast your PC is, this typically only takes a few seconds.

## Results Window
1. For each table with matches..
   1. Scanner - tables with issues and fixes.
   1. Rebuilder - tables with merges
1. Usage..
   1. Use the filter options (text search, content, and criteria) to find any specific table content you wna to review.
   1. Expand the table to inspect any issues.
   1. Right click the issues to get some nifty context features.. open file, show in explorer, copy path, etc.
   <div><a href="https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/results.png">
<img src=https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/results.png width=800/></div></a>

## Explorer Window (Scanner only)   
1. Explorer - all tables.
      1. Lists ALL of the tables referenced in your front end database.
      2. Links to the IPDB entry if either entries exist in the DB..
         1. IpdbId - used by [PinballY](https://github.com/mjrgh/PinballY)
         1. IpdbNr - used by [PinballX](https://forums.gameex.com/forums/files/file/527-pinballx/)
      1. Tables that are identified..
         1. ✔️ = table is completely clean (valid).
         2. ❗ = table needs some TLC (aka fixing).
      1. Open media files (uses your default applicaiton)
      1. Sort and re-order table columns
   <div><a href="https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/explorer.png">
<img src=https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/explorer.png width=1500/></div></a>

## Statistics Window
1. Top section - if you're super keen, you can review the breakdown of each checked criteria against every checked content type <div><a href="https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/statistics.png">
<img src=https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/statistics.png width=450/></div></a>
    1. Format: xxx/yyy [(<size>)]: <action> www (<size>), <action> zzz (<size>)
       - xxx = tables that have matching content type for the specific criteria
       - yyy = all possible tables defined in your PinballX database file.  n/a for unknown and unsupported, i.e. since there was no corresponding database table entry.
       - <action> = either..
         - ignored = files that were ignored, e.g. for rebuilder didn't satisfy the 'ignore options' 
         - renamed = files that were incorrectly named and have been renamed
         - removed = files that were not required and have been removed
         - merged  = files that were added (rebuilder only)
       - xxx = count of files matching the action
       - <size> = total size of the relevant files
1. Bottom section - when you just want a quick summary of what happened.  Information is contextual.
   1. Scanner    <div><a href="https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/statistics.png">
<img src=https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/statistics.png width=450/></div></a>
      1. Totals
         - Available Tables = total number of tables defineed in your PinballX database.
         - Possible Content = (total number of tables) X (total number of possible content types)
         - Checked Content  = (total number of tables) X (total number of configured content types)
      1. All Files - the size of your VP collection including ALL files, i.e. before any fixes were applied.
      1. Valid Files..
         1. Format: <number of actual files> (<size of files>)
         1. Collection: number of actual files relevant to the number of possible files.  A commplete set would have this number at 100%.  Good luck!!
      1. Fixed and Fixable Files - a quick summary of what's been fixed (or would of been fixed if 'Trainer Wheels' was enabled) broken down into..
         1. renamed - files that were incorrectly named and have been renamed (original file copied to the backup folder)
         2. removed - files that were not required and have been removed (moved to the backup folder)
         3. renamable and removed - files that would of been fixed if the relevant 'Fix' criteria option(s) were selected.
      1. Time taken - nope, it's not broken.. it really was that quick!!
   1. Rebuilder <div><a href="https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/rebuilder/statistics.png">
<img src=https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/rebuilder/statistics.png width=450/></div></a>
      1. Source Files - files from the source folder
         - Total                 = files that were reviewed for merging
         - Matched               = files that matched the criteria
         - Unknown & Unsupported = files that were not matched, i.e. no matching PinballX database entry could be found
      1. Destination files - files in the destination folder
         - Merged  = files that were merged, i.e. matched AND did not fall foul of the ignore criteria
         - Ignored = files that were NOT merged, i.e. didn't match OR matched but fell foul of the ignore criteria
      1. Time taken - nope, it's not broken.. it really was that quick!!

## Logs Window
1. Very useful for inspecting and understanding why the file operations (keep, merge, move, or delete) were performed. <div><a href="https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/logs.png">
<img src=https://github.com/stojy/ClrVpin/raw/master/docs/screenshots/scanner/logs.png width=1500/></div></a>

