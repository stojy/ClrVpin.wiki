###  1. Clean Your Collection
Run "Scannner" with trainer wheels to confirm your collection is 'clean' (based on user preferences).
1. Run "Scanner" _without_ trainer wheels to clean the colleciton.
1. Optionally navigate through your collection to open content and/or view them in explorer

***

###  2. Download New Content
#### A. Update/Fix Local Database (PinballY/X frontend) With Online Information
  1. Select 'fuzzy matching' to check online content against your local content (PinballX/Y database format only)
  1. Run scanner _before _making any changes to ensure your content files are correctly synchronised with your database(s).
  1. Individual table..
     - Add Missing Table - select green add icon ('+' symbol) to add a new table entry
     - Update Matched Table - select blue update icon ('swirl' symbol) to update a matched table entry
     - Update Unmatched Table - select green update icon ('swirl' symbol) to update an unmatched table entry.
     
       _Under normal cirumstances this is NOT required
       as the fuzzy matching logic will automatically link your local table with the online source, but under rare circumstances (e.g. table name is too short)
       then this may not be possible and the following fields can be updated to ensure a successful match to the online source.._
       - _Name_
       - _Manufacturer_
       - _Year_

  1. All tables.. 
     - Select 'Add Missing Info' to add any missing information
     - Select 'Overwrite All Info' to replace any old/incorrect information
  1. Re-run scanner _after_ making any changes to ensure your content files are one again correctly synchronised with your database(s).

#### B. Check For Updated Content (tables, wheels, etc)
  1. Use filters (on the left hand side) to show missing and/or updated content.
  2. Click URL links (on the right hand side) to navigate to the various web sites/forums to download the content.
  3. Unzip content into appropriate folders ready for importing, e.g. .\tables, .\backglasses, .\wheels, etc.

***

###  3. Import New Content To Your Collection
1. Run "Merger" for each content type to merge the files into your collection.
2. Run "Cleaner" to ensure your collection remains clean.  e.g. remove duplicate files.

***

###  4. General Notes
- ***FILES ARE NEVER ACTUALLY DELETED.***  Any files that are renamed, merged, or removed are ***always*** copied to the backup folder.
- Recommend enabling 'Trainer Wheels' on the first pass to confirm (via the log window) that the proposed changes are acceptable 
- For extra instructions you can hover over the various controls to get further help.