ClrVpin supports lots of different workflows.  Below are the most popular workflows with a brief explanation.

<br/><a href="screenshots/home.png"><img src="screenshots/home.png" height=300></a>

<br/>

#  #1 Settings: setup your folder structure
1. Use the setup wizard (blue buttons with the wand icon) to quickly setup your folder structure.
   <br/><a href="screenshots/settings/settings.png"><img src="screenshots/settings/settings.png" height=300></a>

<br/>

#  #2 Cleaner: clean your collection
1. Run Cleaner with trainer wheels enabled to confirm your collection is 'clean' (based on user preferences).
   <br/><a href="screenshots/cleaner/settings.png"><img src="screenshots/cleaner/settings.png" height=300></a>
1. If required, re-run Cleaner _without_ trainer wheels to clean the collection.

<br/>

#  #3 Feeder: download new content
## #3.1 Update your local PinballY/X database
  1. Run Cleaner _before _making any changes to ensure your content files are correctly synchronized with your database(s).
  1. Select 'fuzzy matching' to check online content against your local content (PinballX/Y database format only)
     <br/><a href="screenshots/feeder/settings.png"><img src="screenshots/feeder/settings.png" height=250></a>
  1. Individual table..
     - Add Missing Table - select green add icon ('+' symbol) to add a new table entry
     - Update Matched Table - select blue update icon ('swirl' symbol) to update a matched table entry
     - Update Unmatched Table - select green update icon ('swirl' symbol) to update an unmatched table entry.
     
       _Under normal circumstances this is NOT required
       as the fuzzy matching logic will automatically link your local table with the online source, but under rare circumstances (e.g. table name is too short)
       then this may not be possible and the following fields can be updated to ensure a successful match to the online source.._
       - _Name_
       - _Manufacturer_
       - _Year_

  1. All tables.. 
     - Select 'Add Missing Info' to add any missing information
     - Select 'Overwrite All Info' to replace any old/incorrect information

      <br/><a href="screenshots/feeder/update-info.png"><img src="screenshots/feeder/update-info.png" height=70></a>
  1. Re-run Cleaner _after_ making any changes to ensure your content files are one again correctly synchronized with your database(s).

## #3.2 Download new content (tables, backglasses, DMD, wheels, etc)
  1. Use filters (on the left hand side) to show missing and/or updated content.
  2. Click URL links (on the right hand side) to navigate to the various web sites/forums to download the content.
  <br/><a href="screenshots/feeder/results.png"><img src="screenshots/feeder/results.png" height=250></a>
  3. Ideally unzip content into appropriate folders so that merger can automatically detect the content type.  For example..
  <br/><a href="screenshots/merger/folder-structure.png"><img src="screenshots/merger/folder-structure.png" height=200></a>

<br/>

#  #4 Merger: merge downloaded content into your collection
1. Run Merger for each content type to add the files to your collection.  This must be done one at a time for each content type (e.g. tables, backglass, etc).
  <br/><a href="screenshots/merger/settings.png"><img src="screenshots/merger/settings.png" height=250></a>
2. Run Cleaner to ensure your merged collection is correctly renamed, duplicates removed, etc.

<br/>

#  #5 Explorer: inspect your collection
1. Run Explorer to navigate your existing collection.
2. Filter displayed tables via the filtering options on the left hand side.
  <br/><a href="screenshots/explorer/results.png"><img src="screenshots/explorer/results.png" height=250></a>
3. Open content type via the buttons on the right hand side.

<br/>

# General Notes
- ***FILES ARE NEVER ACTUALLY DELETED.***  Any files that are renamed, merged, or removed are ***always*** copied to the backup folder.
- Recommend enabling 'Trainer Wheels' on the first pass to confirm (via the log window) that the proposed changes are acceptable 
- Hover the mouse of the various options for additional help.
