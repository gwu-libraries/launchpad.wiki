> This page status is: **complete**. It covers m9 through m14_004.

> Issue numbers enclosed in square brackets [ ] can be tested using an automated tool.

## Release: All
Feature: **Launchpad displays non-Roman character sets**. 

* Reference: Django patch applied. [README](https://github.com/gwu-libraries/launchpad/blob/master/README.md) 

* Test Cases (live): [8876792 ](http://findit.library.gwu.edu/item/8876792 ) French diacritics; [11748640 ](http://findit.library.gwu.edu/item/11748640 ) German diacritics; [7771985](http://findit.library.gwu.edu/item/7771985) Chinese characters.
* Test Cases (gwfindit-test): [8876792 ](http://gwfindit-test.wrlc.org/item/8876792 ) French diacritics; [11748640 ](http://gwfindit-test.wrlc.org/item/11748640 ) German diacritics; [7771985](http://gwfindit-test.wrlc.org/item/7771985) Chinese characters.

### m#	Issues
* **14_004** = [248] . [278] . [372] . [394] . [395] . [396] . 388 . 393 
* **14_003** = [358] . [367] . [369] . [370] . [371] . [372] . [374] . [385] . [390]  
* **14_002** = 380 . 379 . 378 . 377 . 376
* **14_001** = [362] . [354] . [353] . [350] . [348] . [344] . [339] . [338] . [337] . [329] . [328] . [327] . [248] . 286 . 360 . 346 . 343 . 340
* **13_001** = [273] . [279] . [302] . [318] . [322] . 316 . 320 . 321 . 323 . 324 
* **12_001** = 230 . 264 . 291 . 296 . 297 . 298 . 299 . 301 . 305 . 308 . 314 . 317
* **11_002** = 238 . 265 . 277 . 292 . 294
* **11_001** = 042 . 254 . 259 . 271 . 272 . 278 . 280 . 281 . 282 
* **10_002** = 269 . 273 . 274 . 275
* **10_001** = 219 . 222 . 229 . 244 . 247 . 252 . 256 . 261 . 262 . 267 . 268  
* **09_004** = 255
* **09_003** = 255
* **09_002** = 226 . 242 . 245 . 246 
* **09_001** = 134 . 166 . 178 . 210 . 216 . 218 . 221 . 223 . 231 . 235

## Release: m14_004 
Release Date: October 18, 2013
This release continues to address problems found during testing after m13. Most issues have more than related issue from previous releases.

Issue: **fix the sid truncation issue, added tests, fix 373**

* References: [Issue **388**](https://github.com/gwu-libraries/launchpad/issues/388) and **373**

* Test Case (live): [EBSCO link](http://findit.library.gwu.edu/log?L=UZ4UG4LZ9G&D=TN5&J=IEEECOMMAG&P=Link&U=http%3A%2F%2Ffindit.library.gwu.edu%2Fitem%2F2503524?genre=article&issn=01636804&title=IEEE+Communications+Magazine&volume=42&issue=7&date=20040701&atitle=XML-Based+Configuration+Management+for+IP+Network+Devices.&spage=84&pages=84-91&sid=EBSCO:Communication+%26+Mass+Media+Complete&aulast=Choi%2c+Mi-Jung)

* Test Case (gwfindit-test): [EBSCO link](http://gwfindit-test.wrlc.org/item/2503524?genre=article&issn=01636804&title=IEEE+Communications+Magazine&volume=42&issue=7&date=20040701&atitle=XML-Based+Configuration+Management+for+IP+Network+Devices.&spage=84&pages=84-91&sid=EBSCO:Communication+%26+Mass+Media+Complete&aulast=Choi%2c+Mi-Jung)

The page with the title "IEEE Communications Society " displays. Click the link at the bottom of the page that says 'Request a copy from another library'; login to WRLC; The field on the ILL form "Where did you find this item cited?" should end with ":GWLP"

Issue: **handle errors better - log before redirect**

* References: [Issue **393**](https://github.com/gwu-libraries/launchpad/issues/393) and **397**
_Check with Dan C. regarding test cases._

#### The following m14_004 tests can be done with the launchpad-autotest scripts. 
It is not necessary to perform these tests from here.

>Issue: **use the LCCN to find related bibs**

>* References: [Issue **248**](https://github.com/gwu-libraries/launchpad/issues/248) 
>* Test Case (gwfindit-prod): [823422](http://gwfindit-prod.wrlc.org/item/823422)
>* Test Case (gwfindit-test): [823422](http://gwfindit-test.wrlc.org/item/823422)

>The only thing that records 823422 and 4407272 have in common is an LCCN value. The page with the title >"The love of the Sacred Heart" displays. There are holdings from Catholic and Georgetown.

>Issue: **JSON for some bibs is not displayed because of unicode decode errors**

>* References: [Issue **278**](https://github.com/gwu-libraries/launchpad/issues/278) and **395**
>* Test Case (gwfindit-prod): [7765894.json](http://gwfindit-prod.wrlc.org/item/7765894.json)
>* Test Case (gwfindit-test): [7765894.json](http://gwfindit-test.wrlc.org/item/7765894.json)

>The page with the title "Arithmetic of finite fields" displays. 

>Issue: **fix related lccn bibs**

>* References: [Issue **394**](https://github.com/gwu-libraries/launchpad/issues/394) fixes **248**
>* Test Case (gwfindit-prod): [823422](http://gwfindit-prod.wrlc.org/item/823422)
>* Test Case (gwfindit-test): [823422](http://gwfindit-test.wrlc.org/item/823422)

>Issue: **fixed bad chars in isbn values using clean_isbn()** fixes 372 

>* References: [Issue **396**](https://github.com/gwu-libraries/launchpad/issues/396) fixes **372**
>* Test Case (live): [12280154](http://findit.library.gwu.edu/item/12280154)
>* Test Case (gwfindit-test): [12280154](http://gwfindit-test.wrlc.org/item/12280154)

>Another case of bad data, After work-around is in place, the page with the title "Des débuts qui 
>comptent!" displays with no problem around the French diacritics.


## Release: m14_003 
Release Date: October 18, 2013
This release addresses problems found during testing after m13. Most issues have more than related issue from previous releases.

Issue: **truncation when db name includes '&' (re m14_001 #340)**

* References: [Issue **373**](https://github.com/gwu-libraries/launchpad/issues/373) and **388** and **340**
* Test Case (live): [EBSCO link](http://findit.library.gwu.edu/log?L=UZ4UG4LZ9G&D=TN5&J=IEEECOMMAG&P=Link&U=http%3A%2F%2Ffindit.library.gwu.edu%2Fitem%2F2503524?genre=article&issn=01636804&title=IEEE+Communications+Magazine&volume=42&issue=7&date=20040701&atitle=XML-Based+Configuration+Management+for+IP+Network+Devices.&spage=84&pages=84-91&sid=EBSCO:Communication+%26+Mass+Media+Complete&aulast=Choi%2c+Mi-Jung)

* Test Case (gwfindit-test): [EBSCO link](http://gwfindit-test.wrlc.org/item/2503524?genre=article&issn=01636804&title=IEEE+Communications+Magazine&volume=42&issue=7&date=20040701&atitle=XML-Based+Configuration+Management+for+IP+Network+Devices.&spage=84&pages=84-91&sid=EBSCO:Communication+%26+Mass+Media+Complete&aulast=Choi%2c+Mi-Jung)

The page with the title "IEEE Communications Society " displays. Click the link at the bottom of the page that says 'Request a copy from another library'; login to WRLC; The field on the ILL form "Where did you find this item cited?" should end with ":GWLP"

#### The following m14_003 tests can be done with the launchpad-autotest scripts. 
It is not necessary to perform these tests from here.

>Issue: **fix invalid matching on OCLC number (caused by 035A containing GM Voyager bibid)**

>* References: [Issue **374**](https://github.com/gwu-libraries/launchpad/issues/374) and **358** and **390**
>* Test Case (live): [7239079](http://findit.library.gwu.edu/item/7239079)
>* Test Case (gwfindit-test): [7239079](http://gwfindit-test.wrlc.org/item/7239079)

>When working correctly, the result set will display the title "Science and the university" with holdings 
>only at GW and GM. Previously it incorrectly included a holding from AU having a call number beginning 
>with AS4.

>Issue: **No CLS request should be shown for GT item that is status DUE(re m14_001 #350)**

>* References: [Issue **367**](https://github.com/gwu-libraries/launchpad/issues/367) and **385** and **350**
>* Test Case (live): [11734014](http://findit.library.gwu.edu/item/11734014)
>* Test Case (gwfindit-test): [11734014](http://gwfindit-test.wrlc.org/item/11734014)

>The page displaying the title "Gone girl : a novel" will display. If a GT holding is DUE, it should not >have a Request link in the Consortium Loan column.

>Issue: **diacritics in title (re m14_001 / m11_002 #277)**

>* References: [Issue **368**](https://github.com/gwu-libraries/launchpad/issues/368) and **369** and **370** and **277**
>* Test Case (live): [7765474](http://findit.library.gwu.edu/item/7765474)
>* Test Case (gwfindit-test): [7765474](http://gwfindit-test.wrlc.org/item/7765474)

>The page with the title "Image analysis and recognition" displays without problems re diacritics. 
>After double checking our code and examining catalog records we found that there are simply some catalog 
>records uploaded from Springer that contained garbled diacritics. Nothing to test. The Resource 
>Description Group is working to identify and fix the problematic catalog records.

>Issue: **Handle diacritic characters in ISBN values**

>* References: [Issue **371**](https://github.com/gwu-libraries/launchpad/issues/371) and **372** 
>* Test Case (live): [12280154](http://findit.library.gwu.edu/item/12280154)
>* Test Case (gwfindit-test): [12280154](http://gwfindit-test.wrlc.org/item/12280154)

>Another case of bad data, After work-around is in place, the page with the title "Des débuts qui 
>comptent!" displays with no problem around the French diacritics.


## Release: m14_002 
Release Date: October 1, 2013

Issue: **README updates: proxy mods**

* Reference: [Issue 376](https://github.com/gwu-libraries/launchpad/issues/376) 
* This commit shows the [new lines](https://github.com/gwu-libraries/launchpad/commit/54a1a825accecca86652e3f9f76c31b15ce8659e) in Readme.md

Issue: **clean up unquoted urls, not from future**

* Reference: [Issue 377](https://github.com/gwu-libraries/launchpad/issues/377) 
* There were 6 [changed files](https://github.com/gwu-libraries/launchpad/commit/9c173da4ac069e1921b56120260e86eca2904842) with 1 addition and 31 deletions. Nothing to test on the UI(?).

Issue: **remove pytz from requirements.txt**

* Reference: [Issue 378](https://github.com/gwu-libraries/launchpad/issues/378)
* This can be verified by checking requirements.txt; pytz was deleted.

Issue: **jExpand.js 404 under Apache**

* Reference: [Issue **379**](https://github.com/gwu-libraries/launchpad/issues/379) and **380** and **338**
* This issue was to fix. a 404 error for /static/js/jExpand.js File apache/lp was [changed](https://github.com/gwu-libraries/launchpad/commit/38c8ae648ecc33d281c4530f38fa075e74b2e855).

## Release: m14_001 
Release Date: August 23, 2013

Summary: Behind the scenes code cleanup. Revisions include matching on LCCNs and matching alternate ISBNs. This brings Launchpad merge criteria in line with Summon. Code also revised to handle new name of "WRLC Shared Collection Facility" instead of "WRLC Center", and using "WRLC Catalog" instead of "Aladin Catalog". Other minor cosmetic changes. Patron use of CLS and ILL links on Launchpad will be tracked via Google Analytics. The item status 'Discharged' will be displayed as "Recently Returned".

All the issues are listed here, some descriptions identify two issues.

Feature: **Add google analytics to track clicks on the CLS and ILL links**

* Reference: [Issue **360**](https://github.com/gwu-libraries/launchpad/issues/360) and **363**
* Test Case (live): [2275276](http://findit.library.gwu.edu/item/2275276)
* Test Case (gwfindit-test): [2275276](http://gwfindit-test.wrlc.org/item/2275276)

The title "Mathematics international" will display. The google analytic tracking method will appear in the html source view, on the ILL link. It will include "['Document Delivery', 'Interlibrary Loan', 'as'] and on the CLS link it will include "['Document Delivery', 'CLS', 'as']

Feature: **write up release / testing notes for m14** 

Reference: [Issue 346](https://github.com/gwu-libraries/launchpad/issues/346)
_Nothing to test_. Ticket resolved by the file you are reading now.

Feature: **code cleanup** 

Reference: [Issue **343**](https://github.com/gwu-libraries/launchpad/issues/343)
_Nothing to test_. Multiple code changes including new z3950 class, key name changes for z3950 server setting, etc.

Feature: **shorten ILLiad/OCLC source ID field**

* Reference: [Issue **340**](https://github.com/gwu-libraries/launchpad/issues/340) and **347**
* Test Case (live):  [OpenURL Request](http://findit.library.gwu.edu/item/3284365?genre=article&issn=01644297&title=Arizona+State+Law+Journal&volume=1974&issue=&date=19740101&atitle=Closing+the+gap%3a+protection+for+mobile+home+owners.&spage=101&pages=101-127&sid=EBSCO:Index+to+Legal+Periodicals+Retrospective%3a+1908-1981+&#40;H.W.+Wilson&#41;&aulast=#) 
* Test Case (test):  [OpenURL Request](http://gwfindit-test.wrlc.org/item/3284365?genre=article&issn=01644297&title=Arizona+State+Law+Journal&volume=1974&issue=&date=19740101&atitle=Closing+the+gap%3a+protection+for+mobile+home+owners.&spage=101&pages=101-127&sid=EBSCO:Index+to+Legal+Periodicals+Retrospective%3a+1908-1981+&#40;H.W.+Wilson&#41;&aulast=#)

The title 'Arizona State law journal' will display. Click the ILL request link at the bottom of the page, 'Request a copy from another Library'. Login if necessary. The ILL form will appear. Near the end of the request form, a field will contain a shorter string for EBSCO, instead of 'EBSCO:Index to Legal Periodicals Retrospective: 1908-1981 (H.W. Wilson):GWLaunchpad'.

Feature: **replace availability status 'Discharged' with 'Recently Returned'**

* Reference: [Issue **286**](https://github.com/gwu-libraries/launchpad/issues/286)
The following bibid  was Discharged as of October 18, 2013. _They might be in a new status by the time this ticket is being tested_. After the change is applied, the wording 'Recently Returned' will be displayed.
12528446, 13207100, 13152106

The issue contains an SQL query that can be run to identify some Discharged items.

#### The following m14_001 tests can be done with the launchpad-autotest scripts. 
It is not necessary to perform these tests from here.

>Feature: **Bug fix: not found in link to GT-held online text**

>* Reference: [Issue **350**](https://github.com/gwu-libraries/launchpad/issues/350)
>* Test Case (live): [2472439](http://findit.library.gwu.edu/item/2472439)
>* Test Case (gwfindit-test): [2472439](http://gwfindit-test.wrlc.org/item/2472439)

>After the change is applied, the title "Paul Theroux" will display. If GT is listed at all,  there will 
>not be a link to full text online that says NOT FOUND.

>Feature: **CLS should be false when permanent location contains MEDIA LAB**

>* Reference: [Issue **348**](https://github.com/gwu-libraries/launchpad/issues/348)
>* Test case (live): [13237084] (http://findit.library.gwu.edu/item/13237084)
>* Test case (gwfindit-test): [13237084] (http://gwfindit-test.wrlc.org/item/13237084)

>A page displaying the equipment "Tripod" displays. There should not be a CLS Request link.

>Feature: **Change link text to WRLC Catalog**

>* Reference: [Issue **344**](https://github.com/gwu-libraries/launchpad/issues/344) and **353**
>* Test Case (live): [11880965](http://findit.library.gwu.edu/item/11880965)
>* Test Case (gwfindit-test): [11880965](http://gwfindit-test.wrlc.org/item/11880965)

>After the change is applied, the wording 'View detailed description of this title in the Aladin Catalog' 
>will change to 'View detailed description of this title in the WRLC Catalog'

>Feature: **update Readme instructions for new GW VMs, Python 2.7**

>* Reference: [Issue **339**](https://github.com/gwu-libraries/launchpad/issues/339) and **354**
>The Readme file should now refer to ENV/lib/python **2.7**

>Feature: **static file jExpand.js missing**

>* Reference: [Issue **338**](https://github.com/gwu-libraries/launchpad/issues/338)
>Google analytics indicated the file was missing. It appears to be in the correct directory. 
>_Nothing to test._

>Feature: **Update code re WRLC Center**

>* Reference: [Issue **337**](https://github.com/gwu-libraries/launchpad/issues/337)
>* Test Case (live): [2344942](http://findit.library.gwu.edu/item/2344942)
>* Test Case (gwfindit-test): [2344942](http://gwfindit-test.wrlc.org/item/2344942)

>The title 'Process, architecture.' will display. The status of the items should say 'Off site' instead of 
>'Checked out', and there should be a Request link in the Consortium Loan column. Other bibids to check 
>2275455, 2275395 (this one has an item in permanent location WRLC).

>Feature: **Fix GT/HU bib-holding error and electronic record link**

>* Reference: [Issue **329**](https://github.com/gwu-libraries/launchpad/issues/329)
>* Test Case (live): [10252886](http://findit.library.gwu.edu/item/10252886)
>* Test Case (gwfindit-test): [10252886](http://gwfindit-test.wrlc.org/item/10252886)

>The page with the title 'Their eyes were watching God' will display. There should not be a holding at 
>Georgetown.

>* Test Case2 (live): [2345905](http://findit.library.gwu.edu/item/2345905)
>* Test Case2 (gwfindit-test): [2345905](http://gwfindit-test.wrlc.org/item/2345905)

>The page with the title 'Hatchet' will display. There should only be one holding at Georgetown.
>The link on the holding goes the [GT Journal finder](http://xr8el9yb8v.search.serialssolutions.com/?V=1.0&L=XR8EL9YB8V&S=JCs&C=HATC&T=marc).

>Feature: **CLS should be false when "Law Library" is contained in holding location**

>* Reference: [Issue **328**](https://github.com/gwu-libraries/launchpad/issues/328)
>* Test Case (live):  [5720976](http://findit.library.gwu.edu/item/5720976) 
>* Test Case (test):  [5720976](http://gwfindit-test.wrlc.org/item/5720976)

>The title 'The law as it could be' will display. The holding at George Mason, Law Library - 3rd Floor 
>should not have a Consortium Loan Request link.

>Feature: **add 020Z to local_settings ISBN lookup index list** 

>* Reference: [Issue **327**](https://github.com/gwu-libraries/launchpad/issues/327) and **362**
>* Test Case (live): [5906202](http://findit.library.gwu.edu/item/5906202) 
>* Test Case (gwfindit-test): [5906202](http://gwfindit-test.wrlc.org/item/5906202) 

>The page with the title 'The Mexico City reader' will be displayed. In addition to print copies at GW, 
>AU, GM, and GT, a WRLC Shared Electronic Book should be included in the holdings.

>Feature: **use the LCCN to find related bibs**

>* Reference: [Issue **248**](https://github.com/gwu-libraries/launchpad/issues/248)
>* Test Case (live): [823422](http://findit.library.gwu.edu/item/823422 )
>* Test Case (gwfindit-test): [823422](http://gwfindit-test.wrlc.org/item/823422 )

>Example of two bibids, same title, with a common LCCN value of 47005000: 823422 and 4407272
>The page with the title 'The love of the Sacred Heart.' should display. There should be a holding from 
>Catholic (mouseover the Request, it should show bibid=823422 on the status bar); the other holding will 
>be from Georgetown (mouseover the Request, it should show bibid=4407272 on the status bar).

## Release: m13_001 
Release Date: May 21, 2013

Summary: Miscellaneous fixes. Revisions include CSS files, local_settings, apis, and requirements.

Features: **Group of fixes regarding Interlibrary loan protocol, encoding**

1. Use query_string for ILL urls rather than query_string_encoded. 
Reference [Issue **320**](https://github.com/gwu-libraries/launchpad/issues/320)

2. Use HTTPS in links to ILLiad rather than HTTP. 
Reference [Issue **324**](https://github.com/gwu-libraries/launchpad/issues/324)

3. Decode ILLiad link before passing the user through. 
Reference [Issue **321**](https://github.com/gwu-libraries/launchpad/issues/321)

* Test Case (live): [/issn/0001-0329](http://findit.library.gwu.edu/issn/0001-0329)
* Test Case (gwfindit-test): [/issn/0001-0329](http://gwfindit-test.wrlc.org/issn/0001-0329)

As a result of the above three issues, when you continue to the ILL form it should NOT display encoded values.

Feature: **Print 'Checked out' instead of 'Charged' as the item status**

* Reference: [Issue 323](https://github.com/gwu-libraries/launchpad/issues/323)
* Test Case (live): http://findit.library.gwu.edu/item/12215445
* Test Case (gwfindit-test): http://gwfindit-test.wrlc.org/item/12215445

Find any item checked out from an institution other than GT. Status should say 'Checked out'

Feature: **toggle OpenURL information**

* Reference: [Issues 316] https://github.com/gwu-libraries/launchpad/issues/316)
Need test case

#### The following m13_001 tests can be done with the launchpad-autotest scripts. 
It is not necessary to perform these tests from here.

>Feature: **Bug Fix: GT and GM items with no matching record in WRLC**
>(see Issue 279 re GT)
>* Reference: [Issue **273**](https://github.com/gwu-libraries/launchpad/issues/273)
>* Test Case (live): [m2001110](http://findit.library.gwu.edu/item/m2001110)
>* Test Case (gwfindit-test): [m2001110](http://gwfindit-test.wrlc.org/item/m2001110)

>The result should show GM's holding for Public policy in Asia.

>Possible new issue regarding title format from z39_50.
>Public policy in Asiaimplications for business and government (sic). Title is 245a Public Policy in Asia, >245h [electronic resource], 245b implications for business and government.

>Feature: **Bug Fix: Handle GT bib with no related WRLC record**

>* Reference: [Issue **279**](https://github.com/gwu-libraries/launchpad/issues/279)
>* Test Case (live): [b23540552](http://findit.library.gwu.edu/item/b12450500)
>* Test Case (gwfindit-test): [b23540552](http://gwfindit-test.wrlc.org/item/b12450500)

>The result should display GT's items for call number E664.T7 U5. The URL will end with item/b12450500

>Feature: **Switched to GW Bootswatch with hosted CDN links** 

>Reference: [Issue **302**](https://github.com/gwu-libraries/launchpad/issues/302)
>* Test Case (live): [10000000](http://findit.library.gwu.edu/item/10000000)
>* Test Case (gwfindit-test): [10000000](http://gwfindit-test.wrlc.org/item/10000000)

>Subtle UI change; verify CDN links are used by viewing the source of the page. Near top of page, script >tags should reference netdna.bootstrapcdn.com

>Feature: **Bug Fix: Handle case where one bad OCLC value does not reject valid numbers**
>* Reference: [Issue **322**](https://github.com/gwu-libraries/launchpad/issues/322)
>* Test Case (live): http://findit.library.gwu.edu/oclc/(OCoLC)751341
>* Test Case (gwfindit-test): http://gwfindit-test.wrlc.org/oclc/(OCoLC)751341

>The title for bibid item/6961368 Is Shakespeare dead? should be displayed.

>Feature: **Move TN5 sersol parameter in API call to settings file** 
>* Reference: [Issue 318](https://github.com/gwu-libraries/launchpad/issues/318)


## Release: m12_001 / m12_002
Release Date: Test deployment Rescheduled for April 23, 2013

The m12_002 release contains minor re-work of issues found in testing m12_001. (Three issues were updated 264, 297, 299, and one new ticket was created, 317)

Summary: 15 issues mostly around ILL and OpenURL

Feature: **Bug Fix: Pass ILLIAD au parameter for authorized form of author, not aulast, aufirst**

* Reference: [Issue 317](https://github.com/gwu-libraries/launchpad/issues/317)
* Test Case (live): [6835374](http://findit.library.gwu.edu/item/6835374)
* Test Case (gwfindit-test): [6835374](http://gwfindit-test.wrlc.org/item/6835374) 
Assuming the book is checked out, there will be an Interlibrary Loan link. Click the Interlibrary Loan link; on the ILL form the author name should be displayed as "Tufte, Edward R., 1942-"

Feature: **Bug Fix: Do not use ISSN stored in 022Y field**

* Reference: [Issue 305](https://github.com/gwu-libraries/launchpad/issues/305)
* Test Case (live): [5842594](http://findit.library.gwu.edu/item/5842594)
* Test Case (gwfindit-test): [5842594](http://gwfindit-test.wrlc.org/item/5842594) 
Should list ISSN 1472-4561 holdings. Mouse over CLS links, status bar should NOT show the holdings are for bibid 2697053 (which is ISSN 0965-092X).

Feature: **Bug Fix: Add error handling to API calls**

* Reference: [Issue 314](https://github.com/gwu-libraries/launchpad/issues/314)
Unable to test scenario where the API call fails except by setting up a test on the server. The try/except clauses have been added to sections of the code that request data from OpenLibrary, google books, Worldcat, and Serials Solutions 360 Link. Some of those can be verified with these links.

* Test Case: Google Books: (live) [9781608053162](http://findit.library.gwu.edu/isbn/9781608053162). 
* Test Case: Google Books: (gwfindit-test): [9781608053162] (http://gwfindit-test.wrlc.org/isbn/9781608053162). 
This page will not have any WRLC holdings, but should have an ILL link for the record.
* Test Case: OpenLibrary: (live): [2247457](http://findit.library.gwu.edu/item/2247457)
* Test Case OpenLibrary: (gwfindit-test): [2247457](http://gwfindit-test.wrlc.org/item/2247457) 
The full text button should link to the full text.
* Test Case: Serials Solutions 360 Link: (live) [2267332](http://findit.library.gwu.edu/item/2267332)
* Test Case: Serials Solutions 360 Link: (gwfindit-test) [2267332](http://gwfindit-test.wrlc.org/item/2267332)
There should be detailed information about each full text online offering, eg from 07/01/1993 to 03/03/2011 Academic Search Premier.
* Test Case: Worldcat: {This test needs to be done on the server}

Feature: **Bug Fix: ILL links are not appearing on journals we don't own**

* Reference: [Issue 296](https://github.com/gwu-libraries/launchpad/issues/296)
* Test Case (live): [issn/1051-0176](http://findit.library.gwu.edu/issn/1051-0176)
* Test Case (gwfindit-test): [issn/1051-0176](http://gwfindit-test.wrlc.org/issn/1051-0176) 
Should display an ILL request link.

Feature: **Bug fix: Handle null 'from' and 'to' text in ebooks with openURLs in holding records**

* Reference: [Issue 297](https://github.com/gwu-libraries/launchpad/issues/297)
* Test Case 1 (live): [10522828](http://findit.library.gwu.edu/item/10522828)
* Test Case 2 (live): [12240885](http://findit.library.gwu.edu/item/12240885)
* Test Case 1 (gwfindit-test): [10522828](http://gwfindit-test.wrlc.org/item/10522828) 
* Test Case 2 (gwfindit-test): [12240885](http://gwfindit-test.wrlc.org/item/12240885) 
Test case 1: It should not say "from to present" next to the Full Text Online button.
Test case 2: There are multiple full text buttons which are vertically aligned.

Feature: **Bug fix: an open library full text online button does not work**

* Reference: [Issue 291](https://github.com/gwu-libraries/launchpad/issues/291)
* Test Case (live): [2247457](http://findit.library.gwu.edu/item/2247457)
* Test Case (gwfindit-test): [2247457](http://gwfindit-test.wrlc.org/item/2247457) 
The full text button should link to the full text.

Feature: **Bug fix: itemscope markup missing for isbns w/external lookup**

* Reference: [Issue 230](https://github.com/gwu-libraries/launchpad/issues/230)
* Test Case (live): [/isbn/1571685154](http://findit.library.gwu.edu/isbn/1571685154)
* Test Case (gwfindit-test): [/isbn/1571685154](http://gwfindit-test.wrlc.org/isbn/1571685154) 
Verify the source code for the page has itemscope/itemtype is not null.

_Five issues related to OpenURL / ILL_

Feature: **Develop 'test openurls' to exercise all potential values for common types**

* Reference: [Issue 301](https://github.com/gwu-libraries/launchpad/issues/301). 
* A [wiki page on this github site](https://github.com/gwu-libraries/launchpad/wiki/OpenURL-Testing) contains documentation. 

Feature: **Add the OCLC number field to the ILL form**

* Reference: [Issue 264](https://github.com/gwu-libraries/launchpad/issues/264). 
* Test Case (live): [7869426](http://findit.library.gwu.edu/item/7869426) 
* Test Case (gwfindit-test): [7869426](http://gwfindit-test.wrlc.org/item/7869426) 
Click the request through ILL link. Authenticate with Aladin. On the ILL form there should be an OCLC number. The field should only contain the OCLC number, no prefix.

Feature: **Clean up OpenURL values passed to ILLiad** and
Feature: **Append ":GWLaunchPad" to source id for ILL**
* Reference: [Issue 298](https://github.com/gwu-libraries/launchpad/issues/298), [Issue 299](https://github.com/gwu-libraries/launchpad/issues/299). 
* Test Case (live): This [link from Ebsco](http://findit.library.gwu.edu/item/7869426?genre=article&issn=15574571&title=American+Journal+of+Food+Technology&volume=7&issue=4&date=20120401&atitle=Effect+of+Gamma+Radiation+and+Low+Temperature+on+Pathogenic+Staphylococcus+aureus+Isolated+from+Pizza.&spage=204&pages=204-213&sid=EBSCO:Academic+Search+Complete&aulast=Arzina%2c+H) brings up the Launchpad page.
* Test Case (gwfindit-test): This [link from Ebsco](http://gwfindit-test.wrlc.org/item/7869426?genre=article&issn=15574571&title=American+Journal+of+Food+Technology&volume=7&issue=4&date=20120401&atitle=Effect+of+Gamma+Radiation+and+Low+Temperature+on+Pathogenic+Staphylococcus+aureus+Isolated+from+Pizza.&spage=204&pages=204-213&sid=EBSCO:Academic+Search+Complete&aulast=Arzina%2c+H) brings up the Launchpad page. 

Click the ILL link; authenticate with Aladin. The ILL form field labelled "Where did you find this item cited?" should contain "EBSCO:Academic Search Complete:GWLaunchpad", not just "GWLaunchpad". Two other examples are on the comments for the ticket.

This issue superceded by #340. Instead of GWLaunchpad expect shorter form, GWLP.

Feature: **Consider both 0.1 and 1.0 identifiers in query string related to ILL link**

* Reference: [Issue 308](https://github.com/gwu-libraries/launchpad/issues/308). 
Nothing to test; code revised to simply pass OpenURL on without modification of the "sid" or "rfid" parameters.

## Release: m11_002
Release Date: 03/20/2013 

Summary: Five issues

Feature: **Bug Fix: Include GT online holdings**

* Reference: [Issue 238](https://github.com/gwu-libraries/launchpad/issues/238)
* Test Case (live): [[10538310](http://findit.library.gwu.edu/item/10538310)] 
* Test Case (gwfindit-test): [[10538310](http://gwfindit-test.wrlc.org/item/10538310)] Returns GT holding, with full-text link.

Feature: **Bug Fix: Display title information**
* Reference: [Issue 277](https://github.com/gwu-libraries/launchpad/issues/277)
* Test Case (live): [[12337921](http://findit.library.gwu.edu/item/12337921)] 
* Test Case (gwfindit-test): [[12337921](http://gwfindit-test.wrlc.org/item/12337921)]
Bibliographic information should now include the title containing diacritics. 

Feature: **Bug Fix: Include the full-text link on GT holdings**
* Reference: [Issue 292](https://github.com/gwu-libraries/launchpad/issues/292)
* Test Case (live): [[7460812](http://findit.library.gwu.edu/item/7460812)] 
* Test Case (gwfindit-test): [[7460812](http://gwfindit-test.wrlc.org/item/7460812)]
The GT holding should have a full text link.

Feature: **Bug Fix: JSON should not fail if unicode is present. Include unicode in json output**
* Reference: [Issue 294](https://github.com/gwu-libraries/launchpad/issues/294)
* Test Case (live): [[7765474](http://findit.library.gwu.edu/item/7765474.json)] 
* Test Case (gwfindit-test): [[7765474](http://gwfindit-test.wrlc.org/item/7765474.json)] The JSON request should not fail, and the output will include unicode.

Feature: **Change the ILLIAD sid to say GWLaunchpad**
* Reference: [Issue 265](https://github.com/gwu-libraries/launchpad/issues/265)
* Test Case (live): [[12222222](http://findit.library.gwu.edu/item/12222222)] 
* Test Case (gwfindit-test): [[12222222](http://gwfindit-test.wrlc.org/item/12222222)]
Retrieve the title; click the link 'Request a copy from another library"; logon to MyAladin if not already logged on; notice the following value should be contained in the URL string "sid=GWLaunchpad" instead of "GWfindit"

This issue superceded by #340. Instead of GWLaunchpad expect shorter form, GWLP.

## Release: m11_001
Release Date: 01/23/2013 

Summary: 15 issues

Feature: **Integration of Serials Solutions 360Link API** providing the name of the vendor and date range coverage for full text online resources.

* Reference [Issue 42] (https://github.com/gwu-libraries/launchpad/commit/5b4f7e2d7072a9e40bed6a1bf091ce94ad13d801)

* Test Case (live): [[2301184](http://findit.library.gwu.edu/item/2301184)] The publishers weekly. George Washington has full text online from multiple vendors, including Gale, Factiva, ABI/Inform, ProQuest, Academic Search Complete, etc.
* Test Case (gwfindit-test): [[2301184](http://gwfindit-test.wrlc.org/item/2301184)] The publishers weekly. George Washington has full text online from multiple vendors, including Gale, Factiva, ABI/Inform, ProQuest, Academic Search Complete, etc.

Feature: **Bug Fix: Exclude ISBN numbers having the word 'set' in the value**. This ensures only one title is returned instead of multiple related titles like a collection of Mark Twain writings.

* Reference: [Issue 254] (https://github.com/gwu-libraries/launchpad/commit/dca00d1bf5c744369ae071aaa880cd1350c1a599)

* Test Case (live): [4110357] search for isbn/0195113454 or [0195090888 (trade ed. set : acid-free paper)](http://findit.library.gwu.edu/isbn/0195090888 (trade ed. set : acid-free paper))
Althought this ISBN value contains set, it should return only three holdings of "A Connecticut Yankee in King Arthur's Court" represented by bibid 4110357. (An ALADIN catalog search by isbn 0195090888 would retrieve a set of 59 bib records.)
* Test Case (gwfindit-test): 
[isbn/0195090888] (http://gwfindit-test.wrlc.org/isbn/0195090888 (trade ed. set : acid-free paper))

Feature: **Bug Fix: Exclude suppressed bib records from the process that finds related bibs by standard number**

* Reference: [Issue 259](https://github.com/gwu-libraries/launchpad/commit/6bf2049bc9f0110df92d7e2a207c18ee2ca6858b)

* Test Case (live): [3747375](http://findit.library.gwu.edu/item/3747375) Bib is suppressed; search return 'No items found'. Search for [isbn/0374273669](http://findit.library.gwu.edu/isbn/0374273669) should return three bib records (it ignored 3747375)
* Test Case (findit-test): [isbn/0374273669](http://gwfindit-test.wrlc.org/isbn/0374273669)

Feature: **Bug Fix: Display link to Georgetown electronic resources**

* Reference: [Issue 271] (https://github.com/gwu-libraries/launchpad/commit/0505cd35d1abe44f7a843295e4ce6e9154ad8445)

* Test Cases (live): These GT titles should have links to GT electronic resources. [12306700](http://findit.library.gwu.edu/item/12306700), [12294804](http://findit.library.gwu.edu/item/12294804)
* Test Case (gwfindit-test): [12294804](http://gwfindit-test.wrlc.org/item/12294804)

Feature: **Bug Fix: Display JSON view in cases where the GM id is not found in Voyager**

* Reference: [Issue 272] (https://github.com/gwu-libraries/launchpad/commit/f290767f5e04bce4d53d1e8b61ab944db0cc0ad8)

* Test Case (live): Request [m2001110.json](http://findit.library.gwu.edu/item/m2001110.json) returns JSON for Mason id 2001110
* Test Case (gwfindit-test): Request [m2001110.json](http://gwfindit-test.wrlc.org/item/m2001110.json) returns JSON for Mason id 2001110

Feature: **Bug Fix: Display JSON view in cases there are Unicode diacritics**

* Reference: [Issue 278] (https://github.com/gwu-libraries/launchpad/commit/18fea6b46e3721264f7034b676c797b8784d23f3)

* Test Case (live): [7765829.json](http://findit.library.gwu.edu/item/7765829.json) successfully returns JSON.
* Test Case (gwfindit-test): [7765829.json](http://gwfindit-test.wrlc.org/item/7765829.json) successfully returns JSON.

Feature: **Cache JSON page views**

* Reference: [Issue 280] (https://github.com/gwu-libraries/launchpad/commit/7a6b3c0e2fc980f39eeed21dd89915ed09a36f66)

* Test Case (live): Request a [JSON](http://findit.library.gwu.edu/item/m2001110.json) view; then request it again. The response to the second request should be immediate.
* Test Case (gwfindit-test): Request a [JSON](http://gwfindit-test.wrlc.org/item/m2001110.json) view; then request it again. The response to the second request should be immediate.
Feature: **Ignore 035a value = bibid when looking up GM bibid** 

* Reference: [Issue 281] (https://github.com/gwu-libraries/launchpad/commit/747fe999a2903e9d793dab6ed8f31bf2a1c208f1)

* Test Case (live): Request for [item/m2763893](http://findit.library.gwu.edu/item/m2763893) should not find a GW bib; it should return "Journey to Persia" held by GM only, with URL .../item/m2763893
* Test Case (gwfindit-test): Request for [item/m2763893](http://gwfindit-test.wrlc.org/item/m2763893) should not find a GW bib; it should return "Journey to Persia" held by GM only, with URL .../item/m2763893

Feature: **Verify 035a value returned from z39.50 is an OCLC number before passing it to OpenLibrary API** 

* Reference: [Issue 282] (https://github.com/gwu-libraries/launchpad/commit/23645ffa4b601760241d1b2759814e49089b9550)

* Test Case (live): GM's bib m2009021 has an 035a value (CaPaEBR)ebr10210251. A request for [item/m2009021](http://findit.library.gwu.edu/item/m2009021) should return GM's title, but no Open Library link.
* Test Case (gwfindit-test): GM's bib m2009021 has an 035a value (CaPaEBR)ebr10210251. A request for [item/m2009021](http://gwfindit-test.wrlc.org/item/m2009021) should return GM's title, but no Open Library link.

## Release: m10_002 
Release Date: 01/09/2013 

Summary: Four issues

Feature: **Bug Fix: Return Georgetown records from z39.50 query (Fix error with conditional test)**.

* Reference: [Issue 269](https://github.com/gwu-libraries/launchpad/commit/e4924efb266610644c55134863690034c397fd9d)

* Test Case (live): [7380262](http://findit.library.gwu.edu/item/7380262) returns "From war to democracy : dilemmas of peacebuilding" held by several libraries and includes Georgetown's holdings.
* Test Case (gwfindit-test): [7380262](http://gwfindit-test.wrlc.org/item/7380262) returns "From war to democracy : dilemmas of peacebuilding" held by several libraries and includes Georgetown's holdings.

Feature: **Bug Fix: Handle GT / GM holdings for items that have no matching WRLC record**.

* Reference: [Issue 273](https://github.com/gwu-libraries/launchpad/commit/3dd42895d1429745db605a68e296a10e41ad0cf5)

* Test Case (live): [http://findit.library.gwu.edu/item/m2001110](http://findit.library.gwu.edu/item/m2001110) returns the title "Public policy in Asia implications for business and government". This example is a full text online holding held only at George Mason. There should be an Interlibrary Loan link. There should not be an Aladin link nor a CLS Request link. 
* Test Case (gwfindit-test): [item/m2001110](http://gwfindit-test.wrlc.org/item/m2001110)

Note: The words "Asia" and "implications" may display without any spacing. _This is caused by a problem with the data not having required delimiters_, not with pymarc.

Feature: **Bug Fix: Handle diacritic characters in author fields as well as title fields**.

* Reference: [Issue 274](https://github.com/gwu-libraries/launchpad/commit/58f770b7ecf7ae66edf134581b61a13788643d82)

* Test Case (live): [12280154](http://findit.library.gwu.edu/item/12280154) returns "Des débuts qui comptent", a record with French diacritics in title and author fields.
* Test Case (gwfindit-test): [12280154](http://gwfindit-test.wrlc.org/item/12280154) returns "Des débuts qui comptent", a record with French diacritics in title and author fields.

Feature: **Bug Fix: Handle diacritic characters in ISBN values**.

* Reference: [Issue 275](https://github.com/gwu-libraries/launchpad/commit/b1341715ee228adde16ff891a670325fddf3f750)

* Test Case (live): Same as issue 274 above, [12280154](http://findit.library.gwu.edu/item/12280154). You can't see the Voyager bib_index table here, but the full ISBN value contains diacritics.
* Test Case (gwfindit-test): Same as issue 274 above, [12280154](http://gwfindit-test.wrlc.org/item/12280154). You can't see the Voyager bib_index table here, but the full ISBN value contains diacritics.

## Release: m10_001
Release Date: 12/19/2012

Feature: **Bug Fix: Fixed LCCN parser rules to avoid invalid OpenLibrary match**.

* Reference: [Issue 268] (https://github.com/gwu-libraries/launchpad/commit/f3ebc910a832525a00e01b5bbe133ce33972e50a)

* Test Case (live): [2655915] (http://findit.library.gwu.edu/item/2655915). This search returns one holding from GT and CU. There should not be an OpenLibrary link.
* Test Case (gwfindit-test): [2655915] (http://gwfindit-test.wrlc.org/item/2655915). This search returns one holding from GT and CU. There should not be an OpenLibrary link.

Feature: **Bug Fix: Clean ISBN before calling OpenLibrary fixes assertion errors**.

* Reference: [Issue 267] (https://github.com/gwu-libraries/launchpad/commit/e26ddf02f66c74d4408a77462256589a403c2d0a)

* Test Case (live): This search results in a book which is not available at WRLC libraries. (http://findit.library.gwu.edu/isbn/0253327369). The Heritage of Russian Verse.
* Test Case (gwfindit-test): This search results in a book which is not available at WRLC libraries. (http://gwfindit-test.wrlc.org/isbn/0253327369). The Heritage of Russian Verse.

Feature: **Bug Fix: Handle KeyError when missing LCCN**.

* Reference: [Issue 262] (https://github.com/gwu-libraries/launchpad/commit/fcff690d619e4a2fa7c68f58637435ecfed50d92)

* Test Case (live): [84197] (http://findit.library.gwu.edu/item/84197) This item search returns No Items Found page without error.
*Test Case (gwfindit-test): [84197] (http://gwfindit-test.wrlc.org/item/84197) This item search returns No Items Found page without error.

Feature: **Add OpenLibrary links to non_wrlc_item() view**

* Reference: [Issue 261] (https://github.com/gwu-libraries/launchpad/issues/261)

* Test Case (live): [2253936] (http://findit.library.gwu.edu/item/2253936) 
* Test Case (gwfindit-test): [2253936] (http://gwfindit-test.wrlc.org/item/2253936) 

The location Internet Archive Open Library lists call number OL6710196M with a button 'full text online'

Feature: **display problem when diacritics are in the title**

* Reference: [Issue 256] (https://github.com/gwu-libraries/launchpad/issues/256)

* Test Case (live): [11587135] (http://findit.library.gwu.edu/item/11587135) 
* Test Case (gwfindit-test): [11587135] (http://gwfindit-test.wrlc.org/item/11587135) 

The title and author include Chinese characters. This relies on a step in the deployment process that can inadvertently be missed. The step updates a Django setting. This test is now done on All deployments.

Feature: **change css and favicon.ico to agree with new GW styles**

* Reference: [Issue 247] (https://github.com/gwu-libraries/launchpad/issues/247)

* Test Case (live): [11000000] (http://findit.library.gwu.edu/item/11000000) 
* Test Case (gwfindit-test): [11000000] (http://gwfindit-test.wrlc.org/item/11000000)

The top right icon is a square GW logo; the source code shows libheader7_lite.css

Feature: **handle empty items from external APIs**

* Reference: [Issue 252] (https://github.com/gwu-libraries/launchpad/issues/252)

_No examples to test this issue._


Feature: **Match on GT library id when searching items with prefix of ".b"** Avoid conflict with Howard Millenium record with same id.

* Reference: [Issue 244] (https://github.com/gwu-libraries/launchpad/commit/ec46ff6561eee2b3788ce35721832258bbb6a799)

* Test Case (live): [.b1001780x] (http://findit.library.gwu.edu/item/.b1001780x) Search returns GT-owned title "Time's arrow and evolution" (WRLC bibid 4212123)
* Test Case (gwfindit-test): [.b1001780x] (http://gwfindit-test.wrlc.org/item/.b1001780x) Search returns GT-owned title "Time's arrow and evolution" (WRLC bibid 4212123)

Feature: **CLS should be false for law libraries**

* Reference: [Issue 229] (https://github.com/gwu-libraries/launchpad/issues/229)

* Test Case (live): [5720976] (http://findit.library.gwu.edu/item/5720976) 
* Test Case (gwfindit-test): [5720976] (http://gwfindit-test.wrlc.org/item/5720976)

This example contains institutions where the name contains Law as in Howard and Jacob Burns. There is no CLS link. 

Feature: **schema.org and humans.txt markup conflicts around "author"**

* Reference: [Issue 222] (https://github.com/gwu-libraries/launchpad/issues/222)

* Test Case (live): [11222860] (http://findit.library.gwu.edu/item/11222860) 
* Test Case (gwfindit-test): [11222860] (http://gwfindit-test.wrlc.org/item/11222860)

View page source. Verify it contains itemprop="author"

Feature: **add links to full text at internet archive**

* Reference: [Issue 219] (https://github.com/gwu-libraries/launchpad/issues/219)

* Test Case (live): [4403350] (http://findit.library.gwu.edu/item/4403350) 
* Test Case (gwfindit-test): [4403350] (http://gwfindit-test.wrlc.org/item/4403350)

Result includes Internet Archive / Open Library OL7073342M with 'Full text online' button.

## Release: m9_003 / m9_004
Release Date: 12/13/2012

Summary: One issue

Feature: **Fix bibids with unicode return error 503**

Reference: [Issue 255](https://github.com/gwu-libraries/launchpad/issues/255)
* Test Case (live): [11534929](http://findit.library.gwu.edu/item/11534929 )
* Test Case (gwfindit-test): [11534929](http://gwfindit-test.wrlc.org/item/11534929 )

Returns title beginning with 'Zwanzigster Bericht...'

## Release: m9_002
Release Date: 11/29/2012

Summary: Four issues

Feature: **Handle GT bibid from Summon having no corresponding WRLC bib record**

Reference: [Issue 246](https://github.com/gwu-libraries/launchpad/issues/246)
* Test Case (live): [b23785275](http://findit.library.gwu.edu/item/b23785275 )
* Test Case (gwfindit-test): [b23785275](http://gwfindit-test.wrlc.org/item/b23785275 )

Returns title 'The Jesuits; their foundation and history' from GT. There will be no CLS request link because there is no corresponding record in WRLC Voyager.

Feature: **Handle GM bibid from Summon having no corresponding WRLC bib record**

Reference: [Issue 245](https://github.com/gwu-libraries/launchpad/issues/245)
* Test Case (live): [m2792424](http://findit.library.gwu.edu/item/m2792424)
* Test Case (gwfindit-test): [m2792424](http://gwfindit-test.wrlc.org/item/m2792424)

Returns title 'Moodle 2.0 e-learning...' from GM. There will be no CLS request link because there is no corresponding record in WRLC Voyager.

Feature: **Fix broken SMS link**

Reference: [Issue 242](https://github.com/gwu-libraries/launchpad/issues/242)
* Test Case (live): [7267502](http://findit.library.gwu.edu/item/7267502)
* Test Case (gwfindit-test): [7267502](http://gwfindit-test.wrlc.org/item/7267502)

Click the text / email icon next to an item status. The text / email window should open.

Feature: **Handle GT bibid having terminal digit of 'x'**

Reference: [Issue 226](https://github.com/gwu-libraries/launchpad/issues/226)
* Test Case (live): [b1255201x](http://findit.library.gwu.edu/item/b1255201x)
* Test Case (gwfindit-test): [b1255201x](http://gwfindit-test.wrlc.org/item/b1255201x)

Returns results for 'The Andean group; a case study...' (item 4454725)

## Release: m9_001
Release Date: 11/13/2012

Summary: 11 issues

Feature: **Catch empty bib in JSON view**

Reference: [Issue 235](https://github.com/gwu-libraries/launchpad/issues/235)
* Test Case (live): [20.json](http://findit.library.gwu.edu/item/20.json)
* Test Case (gwfindit-test): [20.json](http://gwfindit-test.wrlc.org/item/20.json)

Returns an empty JSON structure '{ }'

Feature: **CLS should also be false for location DA: Qatar Stacks**

Reference: [Issue 231](https://github.com/gwu-libraries/launchpad/issues/231)
* Test Case (live): [7326072](http://findit.library.gwu.edu/item/7326072)
* Test Case (gwfindit-test): [7326072](http://gwfindit-test.wrlc.org/item/7326072)

GT's holding at Qatar stacks should not have a CLS Request link.
These GT items also ineligible for CLS because they are at campuses outside of the United States:
[b13808011] (http://findit.library.gwu.edu/item/b13808011)= Turkey;
[b23136297] (http://findit.library.gwu.edu/item/b23136297)= Italy

Feature: **Show bound periodical notes**

Reference: [Issue 223](https://github.com/gwu-libraries/launchpad/issues/223)
* Test Case (live): [2262190](http://findit.library.gwu.edu/item/2262190)
* Test Case (gwfindit-test): [2262190](http://gwfindit-test.wrlc.org/item/2262190)

Notes for Gelman Periodicals holding are displayed.

Feature: **Ignore holding from location GW Online if it has no items nor a link to online resource**

Reference: [Issue 221](https://github.com/gwu-libraries/launchpad/issues/221) AND
Reference: [Issue 220](https://github.com/gwu-libraries/launchpad/issues/220)

* Test Case (live): [11593504](http://findit.library.gwu.edu/item/11593504)
* Test Case (gwfindit-test): [11593504](http://gwfindit-test.wrlc.org/item/11593504)

GW's holding is not included in the display. 

Feature: **Add "feedback" form to landing page**

Reference: [Issue 218](https://github.com/gwu-libraries/launchpad/issues/218)
* Test Case (live): [250052](http://findit.library.gwu.edu/item/250052)
* Test Case (gwfindit-test): [250052](http://gwfindit-test.wrlc.org/item/250052)

Any result page will do. There should be a link in the header 'Found a Problem?' which opens a Google doc form.

Feature: **Sort items within same holding location by status and then by callnumber**

Reference: [Issue 216](https://github.com/gwu-libraries/launchpad/issues/216)
* Test Case (live): [2265350](http://findit.library.gwu.edu/item/2265350)
* Test Case (gwfindit-test): [2265350](http://gwfindit-test.wrlc.org/item/2265350)

Gelman Global Resources Center holdings are sorted by volume.

Feature: **Many GT Dahlgren titles display title info but no library or holding line**

Reference: [Issue 210](https://github.com/gwu-libraries/launchpad/issues/210)
* Test Case (live): [.b24179062] http://findit.library.gwu.edu/item/.b24179062)
* Test Case (gwfindit-test): [.b24179062](http://gwfindit-test.wrlc.org/item/.b24179062)

GT's Dahlgren Medical book 'Tuberculosis' displays with holdings.

Feature: **Long title More/Less toggle refinement**

Reference: [Issue 178](https://github.com/gwu-libraries/launchpad/issues/178)
* Test Case (live): [8578438](http://findit.library.gwu.edu/item/8578438)
* Test Case (gwfindit-test): [8578438](http://gwfindit-test.wrlc.org/item/8578438)

This is an adjustment on issue 76. In the test case above, the text should say Show or Hide.  The toggle will appear based on two values in local_settings.py -- on titles n1 characters or longer if there are at least n2 leftover characters. (Recommended n1=255 / n2=80)


Feature: **Apply these rules for GW SPEC catalog record for finding aids**

Reference: [Issue 166](https://github.com/gwu-libraries/launchpad/issues/166)
* Test Case (live): [3053324](http://findit.library.gwu.edu/item/3053324)
* Test Case (gwfindit-test): [3053324](http://gwfindit-test.wrlc.org/item/3053324)

There should be a link 'View the Finding Aid' displayed under the call number 'MS2025'. The Status is Off-site, and there is no CLS Request or Interlibrary Loan link. In addition to the temporary location WRLC Center, the location text 'Gelman Special Collections' is displayed.

Feature: **provide hide/show toggle for long lists of serial holdings**

Reference: [Issue 134](https://github.com/gwu-libraries/launchpad/issues/134)
* Test Case (live): [2262190](http://findit.library.gwu.edu/item/2262190)
* Test Case (gwfindit-test): [2262190](http://gwfindit-test.wrlc.org/item/2262190)

GW's location Gelman Periodicals and GT's location Off-Campus Shelving have long lists of holdings. A toggle Show / Hide displays after the first six or seven items.

### Continue
[Milestones m1 through m8_003](Release-Summary-Milestones-m1-to-m8)