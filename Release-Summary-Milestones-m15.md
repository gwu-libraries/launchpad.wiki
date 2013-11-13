### Release: m15_001 
Release Date: November xx, 2013
This release primarily focused on adding the bibliographic details

* **15_001** = 403 . 415 . 365 . 389 . 180 . 409 . 416 . 400 . 

Issue: **certain records are causing maximum open cursors to be exceeded**

* References: [Issue **403**](https://github.com/gwu-libraries/launchpad/issues/403) 
* Test Case (live): [12627688](http://gwfindit-test.wrlc.org/item/12627688)
* Test Case (gwfindit-test): [12627688](http://gwfindit-prod.wrlc.org/item/12627688)

Some GT records with Arabic script that were imported into Voyager from GT's ILS had garbled unicode that caused launchpad to error-out. The page with the title "al-ʻAwlamah wa-atharuhā fī al-fikr al-mālī wa-al-naqdī" displays.