# Tidbits
Miscellaneous tidbits of information that whilst isn't strictly ClrVpin specific, is hopefully useful anyway.

## Creating POVs
Invoke via a batch file

`FORFILES /M *.vpx /C "cmd /c if not exist @fname.pov echo exporting @file && vpinballx -Pov @file"`

## Trimming Wheel Images
Install [magick](https://imagemagick.org/) and then invoke via a batch file "trim.bat"

`md trimmed`

`magick *.png -trim -set filename:f %%t trimmed/%%[filename:f].png`
