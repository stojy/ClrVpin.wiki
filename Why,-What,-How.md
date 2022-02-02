# Why
Several reasons..
1. I got tired of spending countless hours ___manually___ maintaining the assorted Visual Pinball file collections (front end media, tables, backglasses, etc).
2. The third party alternatives which attempt to fill the gap fall short (in my view) in several ways..
   - Not open source solutions. Given that the entire Visual Pinball community is driven by open source technology, it's quite upsetting to see closed/proprietary solutions trying to fill the gap.
   - Not 'smart enough' to handle the non-standardized naming conventions used by table/content authors (e.g. versioning, authors initials, versioning, spaces, etc)
   - Not anonymous as they require account registration.  Some of which are also monetized 😞

***What I really wanted was a ClrMamePro equivalent for Visual Pinball where these tasks can be automated.  But written as an open source solution (which incidentally ClrMamePro is not)***.

Which has thus given birth to this project.. [ClrVpin](https://github.com/stojy/ClrVpin)

# What
- Manages your entire pinball collection based on these databases..
  - Your personal PinballX (or PinballY) database file(s)
  - VPS database
- A fast, lightweight, and modern desktop application written entirely in WPF using c# and targetting the latest v6 .net.
- A 100% open source solution that runs anonymously (i.e. no account signups required)
- [PinballY](https://github.com/mjrgh/PinballY) friendly (the open source equivalent of PinballX)

# How
- Map out all aspect sof the the manual journey/workflows involved in maintaining the VP collectiona
- Automate the manual workflows to remove all the tiresome stuff