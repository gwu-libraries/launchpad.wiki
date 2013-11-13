### Release: m15_001 
Release Date: November xx, 2013
This release primarily focused on adding the bibliographic details

* **15_001** = 365 . 403 . 415 . 389 . 180 . 409 . 416 . 400 . 

Issue: **improve print view**
* References: [Issue **389**](https://github.com/gwu-libraries/launchpad/issues/389)
* Test Case (live): [2355382](http://gwfindit-test.wrlc.org/item/2355382)
* Test Case (gwfindit-test): [2355382](http://gwfindit-prod.wrlc.org/item/2355382)

The page with the title "Frank Lloyd Wright's Hanna House" displays. Use the browser print command. The title font should not be larger than the font for the library names.

Issue: **handle pytz install issue; doesn't load in as egg with pip**
* References: [Issue **365**](https://github.com/gwu-libraries/launchpad/issues/365)
_nothing to test in ui_

Issue: **certain records are causing maximum open cursors to be exceeded**

Issue: **fixed the infinite recursion in ge_tbib_data, fixes #403**

* References: [Issue **403**](https://github.com/gwu-libraries/launchpad/issues/403) and **415**
* Test Case (live): [12627688](http://gwfindit-test.wrlc.org/item/12627688)
* Test Case (gwfindit-test): [12627688](http://gwfindit-prod.wrlc.org/item/12627688)

Some GT records with Arabic script that were imported into Voyager from GT's ILS had garbled unicode that caused launchpad to error-out. The page with the title "al-ʻAwlamah wa-atharuhā fī al-fikr al-mālī wa-al-naqdī" displays.
