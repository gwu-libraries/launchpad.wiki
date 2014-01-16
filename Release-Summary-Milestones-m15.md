> This page status is: **complete**. It covers m15_003, 15_002, 15_001.
> Issue numbers enclosed in square brackets [ ] can be tested using casperjs automated scripts (see launchpad-autotest repository).

## Release: All
Feature: **Launchpad displays non-Roman character sets**. 

* Reference: Django patch applied. [README](https://github.com/gwu-libraries/launchpad/blob/master/README.md) 

* Test Cases (live): [8876792 ](http://findit.library.gwu.edu/item/8876792 ) French diacritics; [11748640 ](http://findit.library.gwu.edu/item/11748640 ) German diacritics; [7771985](http://findit.library.gwu.edu/item/7771985) Chinese characters.
* Test Cases (gwfindit-test): [8876792 ](http://gwfindit-test.wrlc.org/item/8876792 ) French diacritics; [11748640 ](http://gwfindit-test.wrlc.org/item/11748640 ) German diacritics; [7771985](http://gwfindit-test.wrlc.org/item/7771985) Chinese characters.

### Release: m15_003 
Release Date: January 6, 2014

* **15_003** = [479] . [480]. [481] . [482] . [487] . [493]

Issues resolved by updating GM ip address in local settings: **478,483,484,485** Issue resolved with fix of bad data: **486** Consider new issue for future test.

All m15-003 issues may be tested with casperjs auto test scripts

>Issue: **m12_001 issue 264 does not work in m15_002** 
>and
>Issue: **missing dict key not checked defensively**
>* References: [Issue **479**](https://github.com/gwu-libraries/launchpad/issues/479) and **482** / 491
>* Test Case (live): [7869426](http://gwfindit-prod.wrlc.org/item/7869426)
>* Test Case (gwfindit-test): [7869426](http://gwfindit-test.wrlc.org/item/7869426)

>The page with the title 'American Journal of Food Technology' displays. There are two GW Full text online >links and a GT holding.

>Issue: **m15_002 issue 417 (re purl.access.gpo.gov) didn't merge correctly**
>* References: [Issue **480**](https://github.com/gwu-libraries/launchpad/issues/480) and **492**
>* Test Case (live): [9239000](http://gwfindit-prod.wrlc.org/item/9239000)
>* Test Case (gwfindit-test): [9239000](http://gwfindit-test.wrlc.org/item/9239000)

>There should not be a lock icon on the GM and GT full text links because they are to purl.access.gpo.gov

>Issue: **m15_002 #428 (remove OCLC code) didn't merge with master**
>* References: [Issue **481**](https://github.com/gwu-libraries/launchpad/issues/481) 
>* Test Case (live): [836250](http://gwfindit-prod.wrlc.org/item/836250)
>* Test Case (gwfindit-test): [836250](http://gwfindit-test.wrlc.org/item/836250)

>The Details tab should not include a label for OCLC Code or the values DCUU DCUU DCUQ DCUQ

>Issue: **m10_001 issue #261 (open library link) missing in m15_002**
>* References: [Issue **487**](https://github.com/gwu-libraries/launchpad/issues/487)  and **489**
>* Test Case (live): [2253936](http://gwfindit-prod.wrlc.org/item/2253936)
>* Test Case (gwfindit-test): [2253936](http://gwfindit-test.wrlc.org/item/2253936)

>The page with the title 'Life on the Mississippi' displays with an Internet Archive / Open Library full >text online button.

>Issue: **record 7765645 returns not found**
>* References: [Issue **493**](https://github.com/gwu-libraries/launchpad/issues/493) and **494**
>* Test Case (live): [7765645 ](http://gwfindit-prod.wrlc.org/item/7765645 )
>* Test Case (gwfindit-test): [7765645 ](http://gwfindit-test.wrlc.org/item/7765645 )

>The page with the title 'Embedded computer systems' displays.

### Release: m15_002 
Release Date: December 20, 2013 (rolled back 12/21 to m15_001)

* **15_002** = 357 . 422 . 424 . 432 . 437 . 446 . [355] . [398] . [417] . [418] . [419] . [420] . [421] . [426] . [427] . [428] . [431] . [433] . [434] . [444] . [450] . [454] . [458] . [464]

Issue: **set rft.genre=unknown to article for ILL**
* References: [Issue **357**](https://github.com/gwu-libraries/launchpad/issues/357) and **443**
* Test Case (live): [openurl link](http://findit.library.gwu.edu/issn/0373-6237?&url_ver=Z39.88-2004&url_ctx_fmt=info:ofi/fmt:kev:mtx:ctx&rft_val_fmt=info:ofi/fmt:kev:mtx:journal&rft.atitle=JEAN-FRANCOIS%20BERGIER%20%281931-2009%29&rft.aufirst=Francoise&rft.aulast=Vannotti&rft.date=2010&rft.epage=632&rft.genre=unknown&rft.issn=0373-6237&rft.issue=2&rft.jtitle=BIBLIOTHEQUE%20DE%20L%20ECOLE%20DES%20CHARTES&rft.pages=629-632&rft.spage=629&rft.stitle=BIBL%20EC%20CHARTES&rft.volume=168&rfr_id=info:sid/www.isinet.com:WoK:WOS#)
* Test Case (gwfindit-test): [openurl link](http://gwfindit-test.wrlc.org/issn/0373-6237?&url_ver=Z39.88-2004&url_ctx_fmt=info:ofi/fmt:kev:mtx:ctx&rft_val_fmt=info:ofi/fmt:kev:mtx:journal&rft.atitle=JEAN-FRANCOIS%20BERGIER%20%281931-2009%29&rft.aufirst=Francoise&rft.aulast=Vannotti&rft.date=2010&rft.epage=632&rft.genre=unknown&rft.issn=0373-6237&rft.issue=2&rft.jtitle=BIBLIOTHEQUE%20DE%20L%20ECOLE%20DES%20CHARTES&rft.pages=629-632&rft.spage=629&rft.stitle=BIBL%20EC%20CHARTES&rft.volume=168&rfr_id=info:sid/www.isinet.com:WoK:WOS#)

The page for "Bibliothèque de l'Ecole des charte" displays. Click the Interlibrary Loan link. Scroll to the end of the URL. It should not say "...&rft.genre=unknown"

Issue: **do not create link to Surveyor based on non-roman characters**
* References: [Issue **422**](https://github.com/gwu-libraries/launchpad/issues/422) and **477**
* Test Case (live): [2272263](http://gwfindit-prod.wrlc.org/item/2272263)
* Test Case (gwfindit-test): [2272263](http://gwfindit-test.wrlc.org/item/2272263)

The page with the title 'Shi san jing zhu shu' displays. The Chinese characters should not be links.

Issue: **Analytics: modify js to include new aggregated account**
* References: [Issue **424**](https://github.com/gwu-libraries/launchpad/issues/424) and **430**

_Add 'aggregate._trackPageview' lines to base.html template in the Analytics js._

Issue: **open a new window when the user selects an author or subject link to Surveyor**
* References: [Issue **432**](https://github.com/gwu-libraries/launchpad/issues/432) and **440**

_Retrieve any record; select author or subject link; new window should open._

Issue: **remove thin grey border line above tabs**
* References: [Issue **437**](https://github.com/gwu-libraries/launchpad/issues/437) and  **448**

_Retrieve any record; there should not be a horizontal line along the top of the tabs._

Issue: **use settings_value in templates instead of explicitly defining context vars for settings**
* References: [Issue **446**](https://github.com/gwu-libraries/launchpad/issues/458) and **447**
_No UI test._


#### The following m15_002 tests can be done with the launchpad-autotest scripts. 
It is not necessary to perform these tests from here.

>Issue: **ignore LOC TOC links in bib records**
>* References: [Issue **355**](https://github.com/gwu-libraries/launchpad/issues/355) and **445**
>* Test Case (live): [5720976](http://gwfindit-prod.wrlc.org/item/5720976)
>* Test Case (gwfindit-test): [5720976](http://gwfindit-test.wrlc.org/item/5720976)

>The page with the title 'the law as it could be' displays. There is not a Full text online link.

>Issue: **change button text when link contains findit.library.gwu.edu/item/**
>* References: [Issue **398**](https://github.com/gwu-libraries/launchpad/issues/398) and **442**
>* Test Case (live): [12714734 ](http://gwfindit-prod.wrlc.org/item/12714734 )
>* Test Case (gwfindit-test): [12714734 ](http://gwfindit-test.wrlc.org/item/12714734 )

>The page with the title 'The New York teacher.' displays. There is button labelled 'Bound with item'.
>The button links to item 12713487

>Issue: **do not show lock icon, when link is to a document at purl.access.gpo.gov**
>* References: [Issue **417**](https://github.com/gwu-libraries/launchpad/issues/417) and **441**
>* Test Case (live): [9239000](http://gwfindit-prod.wrlc.org/item/9239000)
>* Test Case (gwfindit-test): [9239000](http://gwfindit-test.wrlc.org/item/9239000)

>The page with the title 'Defense management [electronic resource] ' displays. 
>There is are full text online links. There are no lock icons or text saying 'GM only' or 'GT only'

>Issue: **add MARC tag 351 to details view**
>* References: [Issue **418**](https://github.com/gwu-libraries/launchpad/issues/418) and **451**
>* Test Case (live): [3053346 ](http://gwfindit-prod.wrlc.org/item/3053346 )
>* Test Case (gwfindit-test): [3053346 ](http://gwfindit-test.wrlc.org/item/3053346 )

>The page with the title "Mitch Snyder papers" displays. The notes include "Organized into 3 series: "
>"I. Prison Materials, 1970-1972. II. CCNV. III. Personal/Family Materials."

>Issue: **add MARC tag 545 to details view.**
>* References: [Issue **419**](https://github.com/gwu-libraries/launchpad/issues/419) and **456**
>* Test Case (live): [2377560](http://gwfindit-prod.wrlc.org/item/2377560 )
>* Test Case (gwfindit-test): [2377560](http://gwfindit-test.wrlc.org/item/2377560)

>The page with the title "Chauncey M. Depew papers" displays. The notes include " Executive of New York" 
>"Central Railroad, 1886-1926, serving as president, 1885-1898; politician..."

>Issue: **avoid erroneous match at internet archive based on LCCN alone**
>* References: [Issue **420**](https://github.com/gwu-libraries/launchpad/issues/420) and **470**
>* Test Case (live): [2355382](http://gwfindit-prod.wrlc.org/item/2355382)
>* Test Case (gwfindit-test): [2355382](http://gwfindit-test.wrlc.org/item/2355382)

>The page with the title "Frank Lloyd Wright's Hanna House" displays. There is no link to Internet Archive.

>Issue: **do not include the $6 subfields of 8xx fields**
>* References: [Issue **421**](https://github.com/gwu-libraries/launchpad/issues/421) and **466**
>* Test Case (live): [3939828](http://gwfindit-prod.wrlc.org/item/3939828)
>* Test Case (gwfindit-test): [3939828](http://gwfindit-test.wrlc.org/item/3939828)

>The page with the title "Kizzu sabaibaru : ikinokoru kodomotachi no " displays. The details tab should 
>not have other author prefixes 880-04, 880-05, or subject prefix 880-03

>Issue: **do not include $7 subfield in details for tag 773**
>* References: [Issue **426**](https://github.com/gwu-libraries/launchpad/issues/426) and **467**
>* Test Case (live): [206538](http://gwfindit-prod.wrlc.org/item/206538)
>* Test Case (gwfindit-test): [206538](http://gwfindit-test.wrlc.org/item/206538)

>The page with the title "The proposed amendments to the Constitution... " displays. The details tab should 
>not have "c2as " in front of American Historical Association

>Issue: **add MARC tag 521 to the group of tags labelled Notes**
>* References: [Issue **427**](https://github.com/gwu-libraries/launchpad/issues/427) and **455**
>* Test Case (live): [12605379](http://gwfindit-prod.wrlc.org/item/12605379)
>* Test Case (gwfindit-test): [12605379](http://gwfindit-test.wrlc.org/item/12605379)

>The page with the title "The Cardinal" displays 
>The words "MPAA rating: Not rated" should be included in the notes.

>Issue: **omit tag 049 from Details tab**
>* References: [Issue **428**](https://github.com/gwu-libraries/launchpad/issues/428) and **452**
>* Test Case (live): [836250](http://gwfindit-prod.wrlc.org/item/836250)
>* Test Case (gwfindit-test): [836250](http://gwfindit-test.wrlc.org/item/836250)

>The page with the title "Sermons delivered during the Second Plenar..." displays.
>The label "OCLC Code" and values "DCUU DCUU DCUQ DCUQ" should not be displayed on the details tab.

>Issue: **add OCLC number to Details tab**
>* References: [Issue **431**](https://github.com/gwu-libraries/launchpad/issues/431) and **465**
>* Test Case (live): [2256589 ](http://gwfindit-prod.wrlc.org/item/2256589 )
>* Test Case (gwfindit-test): [2256589 ](http://gwfindit-test.wrlc.org/item/2256589 )

>The page with the title "Sociology and architectural design" displays.
>The label "OCLC Number" and value "(OCoLC)10211529" should be displayed on the details tab.

>Issue: **remove link to WRLC Catalog**
>* References: [Issue **433**](https://github.com/gwu-libraries/launchpad/issues/433) and **476**
>* Test Case (live): [2256589 ](http://gwfindit-prod.wrlc.org/item/2256589 )
>* Test Case (gwfindit-test): [2256589 ](http://gwfindit-test.wrlc.org/item/2256589 )

>The page with the title "Sociology and architectural design" displays.
>There is no link at the top for displaying details in the WRLC catalog.

>Issue: **GT Qatar stacks should be ineligible for CLS**
>* References: [Issue **434**](https://github.com/gwu-libraries/launchpad/issues/434) and **459**
>* Test Case (live): [12881498](http://gwfindit-prod.wrlc.org/item/12881498)
>* Test Case (gwfindit-test): [12881498](http://gwfindit-test.wrlc.org/item/12881498)

>The page with the title "The Interestings" displays.
>There should not be a CLS "Request" link on the Qatar stacks holding

>Issue: **add 022L to local settings ISSN lookup list**
>* References: [Issue **444**](https://github.com/gwu-libraries/launchpad/issues/444) and **449**
>* Test Case (live): [0373-6237](http://gwfindit-prod.wrlc.org/issn/0373-6237)
>* Test Case (gwfindit-test): [0373-6237](http://gwfindit-test.wrlc.org/issn/0373-6237)

>The page with the title "Bibliothèque de l'Ecole des chartes" displays.
>There should holding from UDC

>Issue: **omit tag 082 from Details tab**
>* References: [Issue **450**](https://github.com/gwu-libraries/launchpad/issues/450) and **453**
>* Test Case (live): [12235289](http://gwfindit-prod.wrlc.org/item/12235289)
>* Test Case (gwfindit-test): [12235289](http://gwfindit-test.wrlc.org/item/12235289)

>The page with the title "Google this" displays.
>The Details tab will not have a label "Dewey Decimal Classification" nor the value "025.50285"

>Issue: **invalid literal in clean_lccn**
>* References: [Issue **454**](https://github.com/gwu-libraries/launchpad/issues/454) and **471**
>* Test Case (live): [4044046](http://gwfindit-prod.wrlc.org/item/4044046)
>* Test Case (gwfindit-test): [4044046](http://gwfindit-test.wrlc.org/item/4044046)

>The page with the title "Just and unjust wars displays

>Issue: **unassigned 'num' var**
>* References: [Issue **458**](https://github.com/gwu-libraries/launchpad/issues/458) and **460**
>* Test Case (live): [3080699](http://gwfindit-prod.wrlc.org/item/3080699)
>* Test Case (gwfindit-test): [3080699](http://gwfindit-test.wrlc.org/item/3080699)

>The page with the title "SIGGROUP bulletin" displays.

>Issue: **exclude ISBN values containing Series from related record join**
>* References: [Issue **464**](https://github.com/gwu-libraries/launchpad/issues/464) and **469**
>* Test Case (live): [5608770](http://gwfindit-prod.wrlc.org/item/5608770)
>* Test Case (gwfindit-test): [5608770](http://gwfindit-test.wrlc.org/item/5608770)

>The page with the title "Shakespearean and other literary investigations with the master sleuth..." displays. There are two holdings, one from GW and the other from GM. The only call number is PR4624 .F58 2003 

### Release: m15_001 
Release Date: November 20, 2013
This release primarily focused on adding the bibliographic details

* **15_001** = 389 . 365 . [403] . [415] . [180] . [409] . [416] . [413] . [400] 

Issue: **improve print view**
* References: [Issue **389**](https://github.com/gwu-libraries/launchpad/issues/389)
* Test Case (live): [2355382](http://gwfindit-test.wrlc.org/item/2355382)
* Test Case (gwfindit-test): [2355382](http://gwfindit-prod.wrlc.org/item/2355382)

The page with the title "Frank Lloyd Wright's Hanna House" displays. Use the browser print command. The title font should not be larger than the font for the library names.

Issue: **handle pytz install issue; doesn't load in as egg with pip**
* References: [Issue **365**](https://github.com/gwu-libraries/launchpad/issues/365)
_nothing to test in ui_

* **marc_test.py**
Developers may run tests using launchpad/lp/ui/tests/marc_test.py
Further testing to ensure all MARC fields we specified to include can be done from the [MARC Extraction](https://github.com/gwu-libraries/launchpad/wiki/MARC-Extraction) page. Click any MARC tag to see a page that has the tag.


#### The following m15_001 tests can be done with the launchpad-autotest scripts. 
It is not necessary to perform these tests from here.

>>* **MARC json** (feature added, not related to an issue)
>>JSON format output of the MARC data is available by appending **/marc.json** to the URL.
>> (automated test 15json.js)

>Issue: **certain records are causing maximum open cursors to be exceeded**
>and
>Issue: **fixed the infinite recursion in get_bib_data, fixes #403**

>* References: [Issue **403**](https://github.com/gwu-libraries/launchpad/issues/403) and **415**
>* Test Case (live): [12627688](http://gwfindit-test.wrlc.org/item/12627688)
>* Test Case (gwfindit-test): [12627688](http://gwfindit-prod.wrlc.org/item/12627688)

>Some GT records with Arabic script that were imported into Voyager from GT's ILS had garbled unicode that 
>caused launchpad to error-out. The page with the title "al-ʻAwlamah wa-atharuhā fī al-fikr al-mālī wa-al-
>naqdī" displays.

>Issue: **display more bibinfo from marc record to complete metadata view**

>* References: [Issue **180**](https://github.com/gwu-libraries/launchpad/issues/180) and **409** and **416**

>(Issues 409 and 416 are branch merges)

>* Test Case (live): [119119](http://gwfindit-test.wrlc.org/item/119119)
>* Test Case (gwfindit-test): [119119](http://gwfindit-prod.wrlc.org/item/119119)

>The page with the title "Indian culture and European trade goods" displays. There is a tab labelled 
>'Details'. Clicking the Details tab displays values from the bibliographic record: Subjects, Description,
> Notes, OCLC Code.

>Issue: **reconsider "holdings" vs "location" tab text and header**

>* References: [Issue **413**](https://github.com/gwu-libraries/launchpad/issues/413) 

>* Test Case (live): [119119](http://gwfindit-test.wrlc.org/item/119119)
>* Test Case (gwfindit-test): [119119](http://gwfindit-prod.wrlc.org/item/119119)

>The page with the title "Indian culture and European trade goods" displays. There is a tab labelled 
>'Details' and a tab labelled 'Availability'.

>Issue: **link out to surveyor for subjects, authors**

>* References: [Issue **400**](https://github.com/gwu-libraries/launchpad/issues/400) 

>* Test Case (live): [119119](http://gwfindit-test.wrlc.org/item/119119)
>* Test Case (gwfindit-test): [119119](http://gwfindit-prod.wrlc.org/item/119119)

>The page with the title "Indian culture and European trade goods" displays. 
>There is a link on the author name, 'Quimby, George Irving, 1913- '
>Click the link to verify it opens Surveyor with a search by the author name.
>Click the Details tab; there are links on the Subjects.
>Click a subject link to verify it opens Surveyor with a search by the subject.

>Links will also be provided for **Other Authors** and **Series**
>* Test Case (live): [9292523](http://gwfindit-test.wrlc.org/item/9292523)
>* Test Case (gwfindit-test): [9292523](http://gwfindit-prod.wrlc.org/item/9292523)

>The page with the title "Model and data engineering" displays.
>Click the Details tab; there are links on Other Authors.
>Click an Other Author  link to verify it opens Surveyor with a search by the author.
>Click on a Series link to verify it opens Surveyor with a search by the Series.

### Continue
< Previous [Milestones m9-m14](https://github.com/gwu-libraries/launchpad/wiki/Release-Summary-Milestones-m9-to-m14)
| m15 | [Milestone m16] (https://github.com/gwu-libraries/launchpad/wiki/Release-Summary-Milestone-m16) Next >
