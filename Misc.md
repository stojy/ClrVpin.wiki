# Tidbits
Miscellaneous tidbits of information that whilst isn't strictly ClrVpin specific, is hopefully useful anyway.

## Creating POVs
Invoke via a batch file

`FORFILES /M *.vpx /C "cmd /c if not exist @fname.pov echo exporting @file && vpinballx -Pov @file"`

## Trimming Wheel Images
Install [magick](https://imagemagick.org/) and invoke via a batch file following to trim images of unnecessary white space

`if not exist trimmed mkdir trimmed`

`magick -verbose *.png -fuzz 5%% -trim -set filename:f %%t trimmed/%%[filename:f].png`

