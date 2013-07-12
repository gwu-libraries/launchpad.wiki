> This page status is: **In progress**. It will cover Milestones m1 through m8_003.
> Test cases for later milestones [beginning with m9](Release-Summary-Milestones-m9-to-m13) are also available.

### m#	Issues
* **08_003** = 190 . 211 . 214 . 215 . 217 . 224
* **08_002** = 212
* **08_001** = 136 . 174 . 197 . 199 . 203 . 204 . 206 . 207 . 208 . 209
* **07_002** = 153 . 195 . 196 . 200
* **07_000** = 116 . 129 . 137 . 140 . 143 . 146 . 147 . 148 . 150 . 154 . 155 . 168 . 169 . 170 . 173 . 175 . 179 . 184 . 185 . _187-188 . 191-194_
* **06_003** = 135 . 176 . 177 . 181 . 183
* **06_002** = 151 . 156 . 157 . 158 . 159 . 160 . 161 . 162 . 163 . 164 . 165 . 167
* **06_000** = 059 . 076 . 085 . 096 . 097 . 101 . 102 . 103 . 111 . _112-115_ . _117-120_ . 121 . 123 . 124 . 125. 130 . 132 . 138 . 141 . 149 . 152
* **05_000** = 025 . 039 . 050 . 053 . 057 . 079 . _080-083_ . 086 . 087 . 089 . 091 . 092 . 093 . 094 . 095 . _098-100_ . 104 . 105 . 107 . 108 . 109
* **04_000** = 019 . 032 . 038 . 055 . 058 . 062 . 063 . 064 . 065 . 066 . 067 . 068 . 069 . 070 . 071 . 072 . 073 . 075 . 078
* **03_000** = 022 . 028 . 029 . 030 . 031 . 033 . 034 . 040 . 043 . 044 . 047 . 048 . 049 . 051 . 052 . 054 . 056
* **02_000** = 008 . 009 . 010 . 011 . 012 . 020 . 023 . 024 . 026 . 027
* **01_000** = 001 . 002 . 003 . 004 . 005

## Release m8_003

Feature: **item/* requests fall back to 503 error on proxied remote host**

* Reference: [Issue 224](https://github.com/gwu-libraries/launchpad/issues/224)
* Test Case (live): [testme](http://findit.library.gwu.edu/item/testme)
* Test Case (gwfindit-test): [testme](http://gwfindit-test.wrlc.org/item/testme)

The page with the item not found message should display.

Feature: **unicode error on isbns with openurl data**

* Reference: [Issue 217](https://github.com/gwu-libraries/launchpad/issues/217)
* Test Case (live) [isbn/2745303899] (http://findit.library.gwu.edu/isbn/2745303899?genre=bookitem&isbn=9782745303899&title=Jean-Jacques+Rousseau%2c+politique+et+nation&volume=&issue=&date=20010101&atitle=Politique+et+culture+dans+le+Discours+sur+les+sciences+et+les+arts+et+dans+la+Lettre+%C3%A0+d%27Alembert&spage=823&pages=823-829&sid=EBSCO:MLA+International+Bibliography&aulast=Kawa%C3%AF%2c+Kiyotaka')
* Test Case (gwfindit-test) [isbn/2745303899] (http://gwfindit-test.wrlc.org/isbn/2745303899?genre=bookitem&isbn=9782745303899&title=Jean-Jacques+Rousseau%2c+politique+et+nation&volume=&issue=&date=20010101&atitle=Politique+et+culture+dans+le+Discours+sur+les+sciences+et+les+arts+et+dans+la+Lettre+%C3%A0+d%27Alembert&spage=823&pages=823-829&sid=EBSCO:MLA+International+Bibliography&aulast=Kawa%C3%AF%2c+Kiyotaka')

The page for 'Jean-Jacques Rousseau, politique et nation' should display 

Feature: **read-only clone url in README**

* Reference: [Issue 215](https://github.com/gwu-libraries/launchpad/issues/215)
* Test Case (github) [github] (https://github.com/gwu-libraries/launchpad)

There is a read-only clone option available in github.

Feature: **ensure license matches approved language**

* Reference: [Issue 214](https://github.com/gwu-libraries/launchpad/issues/214)
* Test Case (github) [github] (https://github.com/gwu-libraries/launchpad/blob/master/LICENSE.txt)

The license says "Copyright (c) 2012, The George Washington University".

Feature: **library code 'LL' in config**

* Reference: [Issue 211](https://github.com/gwu-libraries/launchpad/issues/211)
* Test Case (github) [github] (https://github.com/gwu-libraries/launchpad/commit/e7974c49bfef2a39811203df9cbad7e9f5dd9c87)

There is one entry for LL in lp/lp/local_settings.py.template

Feature: **text of online button for streaming audio, video**

* Reference: [Issue 190](https://github.com/gwu-libraries/launchpad/issues/190)
* Test Case (live) [8528955] (http://findit.library.gwu.edu/item/8528955) Listen Online
* Test Case (live) [8583197] (http://findit.library.gwu.edu/item/8583197) Watch Online
* Test Case (gwfindit-test) [8528955] (http://gwfindit-test.wrlc.org/item/8528955) Listen Online
* Test Case (gwfindit-test) [8583197] (http://gwfindit-test.wrlc.org/item/8583197) Watch Online

The text on the button says 'Listen Online' or 'Watch Online' as appropriate.

## Release m8_002

Feature: **ISBN search**

* Reference: [Issue 212](https://github.com/gwu-libraries/launchpad/issues/212)
* Test Case (live): [isbn/0942063147](http://findit.library.gwu.edu/isbn/0942063147)
* Test Case (gwfindit-test): [isbn/0942063147](http://gwfindit-test.wrlc.org/isbn/0942063147)

The page with the GT title 'Museum store management' displays.

## Release m8_001

Feature: **Handle bibs that are None**

* Reference: [Issue 209](https://github.com/gwu-libraries/launchpad/issues/209)
* Test Case (live): [596008](http://findit.library.gwu.edu/item/596008)
* Test Case (gwfindit-test): [596008](http://gwfindit-test.wrlc.org/item/596008)

The page with the title 'World communism; a handbook' displays.

Feature: **Handle the case of multiple bibs when issuing a zoom query**

* Reference: [Issue 208](https://github.com/gwu-libraries/launchpad/issues/208)
* Test Case (live): [7347071](http://findit.library.gwu.edu/item/7347071)
* Test Case (gwfindit-test): [7347071](http://gwfindit-test.wrlc.org/item/7347071)

The page with GT title 'Review of the current status of empowerment zones ...' displays.

Feature: **Fix the global name not defined error**

* Reference: [Issue 207](https://github.com/gwu-libraries/launchpad/issues/207)
* Test Case (live): [10173488](http://findit.library.gwu.edu/item/10173488)
* Test Case (gwfindit-test): [10173488](http://gwfindit-test.wrlc.org/item/10173488)

The page with title 'Trends in the well-being of America's children and youth ...' displays.

Feature: **Fix the unicode encoding error**

* Reference: [Issue 206](https://github.com/gwu-libraries/launchpad/issues/206)
* Test Case (live): [/isbn/1933890517](http://findit.library.gwu.edu/isbn/1933890517)
* Test Case (gwfindit-test): [/isbn/1933890517](http://gwfindit-test.wrlc.org/isbn/1933890517)

The page with title 'A guide to the project management  ...' displays. (It has a registered trademark symbol)

Feature: **do not show online links found in in 856$x**
Feature: **consider converting buttons to a button class**

* Reference: [Issue 204](https://github.com/gwu-libraries/launchpad/issues/204)
* Reference: [Issue 199](https://github.com/gwu-libraries/launchpad/issues/199)
* Test Case (live): [11838484](http://findit.library.gwu.edu/item/11838484)
* Test Case (gwfindit-test): [11838484](http://gwfindit-test.wrlc.org/item/11838484)

The page with title 'Expanding the frontiers of visual analytics   ...' displays. It has an online button for GW and online link for GA. When you mouseover the button you can see the button URL in the tool tip.

Feature: **fix: ISBNs appear in rendered pages with trailing "%20"**

* Reference: [Issue 203](https://github.com/gwu-libraries/launchpad/issues/203)
* Test Case (live): [isbn/9781608053162](http://findit.library.gwu.edu/isbn/9781608053162)
* Test Case (gwfindit-test): [isbn/9781608053162](http://gwfindit-test.wrlc.org/isbn/9781608053162)

The page with title 'The Role of New Technologies...' displays. The ISBN's do not have %20. 

Feature: **fix: GW online resource link appears twice**

* Reference: [Issue 197](https://github.com/gwu-libraries/launchpad/issues/197)

No test required / non-issue.

Feature: **fix: OCLC search in url doesn't work**

* Reference: [Issue 174](https://github.com/gwu-libraries/launchpad/issues/174)
* Test Case (live): [oclc/(OCoLC)10745101](http://findit.library.gwu.edu/oclc/(OCoLC)10745101)
* Test Case (gwfindit-test): [oclc/(OCoLC)10745101](http://gwfindit-test.wrlc.org/oclc/(OCoLC)10745101)

The page with title 'El Rodeo' displays.

Feature: **We should sort items within holdings**
 
* Reference: [Issue 136](https://github.com/gwu-libraries/launchpad/issues/136)
* Test Case (live): [item/3838536](http://findit.library.gwu.edu/item/3838536)
* Test Case (gwfindit-test): [item/3838536](http://gwfindit-test.wrlc.org/item/3838536)

The page with title 'Freedom, power, and political morality' displays. Within a holding location, the Available items are listed first. We do not sort the schools by whether or not they have available items. So American Washington Law is listed before other libraries even though the item statuses are not indicated. (Note: The status is blank because we do not have items in Voyager for AU-WCL holdings, nor do we have access to the AU-WCL catalog.)

## Release m7_002

Feature: **fix SQL in related bibid lookup**

* Reference: [Issue 200](https://github.com/gwu-libraries/launchpad/issues/200)
There are no examples in the issue on which to base a test.

Feature: **fix: email/text on some holdings**

* Reference: [Issue 196](https://github.com/gwu-libraries/launchpad/issues/196)
* Test Case (live): [item/2240327](http://findit.library.gwu.edu/item/2240327)
* Test Case (gwfindit-test): [item/2240327](http://gwfindit-test.wrlc.org/item/2240327)

The page with title 'On the Christian faith' displays; the email/text link on Gallaudet holding works.

Feature: **fix: ISSN not in ILL form**

* Reference: [Issue 195](https://github.com/gwu-libraries/launchpad/issues/195)
* Test Case (live): [item/2707713](http://findit.library.gwu.edu/item/2707713)
* Test Case (gwfindit-test): [item/2707713](http://gwfindit-test.wrlc.org/item/2707713)

The page with title 'Pacific-Basin finance journal' displays with an ILL link at the bottom. Click through to the ILL form, the ISSN 0927-538X should be displayed.

Feature: **consider dumping /bib+canonical crawl strategy**

* Reference: [Issue 153](https://github.com/gwu-libraries/launchpad/issues/153)
There are no examples in the issue on which to base a test.

## Release m7

Feature: **fix: marc856list KeyError**

* Reference: [Issue 194](https://github.com/gwu-libraries/launchpad/issues/194)
* Test Case (live): [2514834](http://findit.library.gwu.edu/item/2514834)
* Test Case (gwfindit-test): [2514834](http://gwfindit-test.wrlc.org/item/2514834)

The page with title 'New directions for child development' displays. Although the GW title has not holding/item, it is displayed. 

Features: **fix: DatabaseError not defined; 3am database shutdown errors**

* Reference: [Issue 193](https://github.com/gwu-libraries/launchpad/issues/193)
* Reference: [Issue 192](https://github.com/gwu-libraries/launchpad/issues/192)

There are no examples in the issue on which to base a test.

Feature: **don't display 852message notes**

* Reference: [Issue 191](https://github.com/gwu-libraries/launchpad/issues/191)
* Test Case (live): [3033416](http://findit.library.gwu.edu/item/3033416)
* Test Case (gwfindit-test): [3033416](http://gwfindit-test.wrlc.org/item/3033416)

The page with title 'TESOL journal' displays. There are messages re v6 and v7, but not the message 'SUBSCRIPTION CANCELLED FOR 2007' (that message is stored in 852 subfield x).

Feature: **if one bib in result is 'suppressed in opac', still show others, if any**

* Reference: [Issue 188](https://github.com/gwu-libraries/launchpad/issues/188)
* Test Case (live): [3154812](http://findit.library.gwu.edu/item/3154812)
* Test Case (gwfindit-test): [3154812](http://gwfindit-test.wrlc.org/item/3154812)

The page with title 'Steichen : a biography' displays.

Feature: **Filter out empty GM and GT records if z3950 connection is down**

* Reference: [Issue 187](https://github.com/gwu-libraries/launchpad/issues/187)
There are no examples in the issue on which to base a test.

Feature: **fix: get related bibs should not include suppress_from_opac bibs**

* Reference: [Issue 185](https://github.com/gwu-libraries/launchpad/issues/185)
* Test Case (live): [11150253](http://findit.library.gwu.edu/item/11150253)
* Test Case (gwfindit-test): [11150253](http://gwfindit-test.wrlc.org/item/11150253)

The page 'We're sorry, but we cannot find anything for 11150253' displays.

* Test Case (live): [2502026](http://findit.library.gwu.edu/item/2502026)
* Test Case (gwfindit-test): [2502026](http://gwfindit-test.wrlc.org/item/2502026)

The page with title 'Later works. Selected and with introductions by John Burnaby' displays.

Feature: **add the NOTE field to dictionary in try/except clause for z3950**

* Reference: [Issue 184](https://github.com/gwu-libraries/launchpad/issues/184)
There are no examples in the issue on which to base a test.

Feature: **WRLC Center should have CLS link (unless perm loc is a restricted location)**

* Reference: [Issue 179](https://github.com/gwu-libraries/launchpad/issues/179) Related 179, 170, 140, 137
* Test Case (live): [3033416](http://findit.library.gwu.edu/item/3033416)
* Test Case (gwfindit-test): [3033416](http://gwfindit-test.wrlc.org/item/3033416)

The page with title 'TESOL journal' displays. The AU copy at WRLC Center is status Off-site. There is a Request link.

Feature: **If periodical holdings have no status, items display a CLS Request**

Feature: **Handle periodical holdings with no items**

* Reference: [Issue 170](https://github.com/gwu-libraries/launchpad/issues/170) Related 179, 170, 140, 137
* Reference: [Issue 140](https://github.com/gwu-libraries/launchpad/issues/140) Related 179, 170, 140, 137

* Test Case (live): [405374](http://findit.library.gwu.edu/item/405374)
* Test Case (gwfindit-test): [405374](http://gwfindit-test.wrlc.org/item/405374)

On this page for 'Physics' the holding from UDC says Van Ness Periodicals. There is no call number, status, or CLS link. It should have a CLS link.

Feature: **Display status as "Off site" for all items at location WRLC Center**

* Reference: [Issue 137](https://github.com/gwu-libraries/launchpad/issues/179) Related 179, 170, 140, 137
* Test Case (live): [2293458](http://findit.library.gwu.edu/item/2293458)
* Test Case (gwfindit-test): [2293458](http://gwfindit-test.wrlc.org/item/2293458)

On this page for 'Environmental chemistry' the holding from GW location WRLC Center says Off-site.

Feature: **exclude AU's location containing 'Ereader' from CLS eligible items**

* Reference: [Issue 175](https://github.com/gwu-libraries/launchpad/issues/175) 
* Test Case (live): [7594399](http://findit.library.gwu.edu/item/7594399)
* Test Case (gwfindit-test): [7594399](http://gwfindit-test.wrlc.org/item/7594399)

On this page for 'The Hunger Games' the holdings from AU location Ereader do have a Request link.

Feature: **change the addition of items to dataset list in try/except block**

* Reference: [Issue 173](https://github.com/gwu-libraries/launchpad/issues/173)
There are no examples in the issue on which to base a test.

Feature: **search ArticlesPlus from the "item not found" page (not Surveyor)**

* Reference: [Issue 171](https://github.com/gwu-libraries/launchpad/issues/171) 
* Test Case (live): [item/0](http://findit.library.gwu.edu/item/0)
* Test Case (gwfindit-test): [item/0](http://gwfindit-test.wrlc.org/item/0)

The item not found page displays. Perform a search, it should direct you to ArticlesPlus.

Feature: **if more than one result for an item, keep only the most recent item status**

* Reference: [Issue 169](https://github.com/gwu-libraries/launchpad/issues/169) 
* Test Case (live): [6290520](http://findit.library.gwu.edu/item/6290520)
* Test Case (gwfindit-test): [6290520](http://gwfindit-test.wrlc.org/item/6290520)

The page with the title 'Philosophers explore The Matrix' displays. The GW item status is Lost--Library Applied. There is not another item with the same call number at Gelman stacks having a different status.

Feature: **Holdings with no data (HU) should be omitted**

* Reference: [Issue 168](https://github.com/gwu-libraries/launchpad/issues/168) 
* Test Case (live): [2240320](http://findit.library.gwu.edu/item/2240320)
* Test Case (gwfindit-test): [2240320](http://gwfindit-test.wrlc.org/item/2240320)

The page with the title 'JAMA : the journal of the American Medical Association' displays. The HU item list contains two entries.

Feature: **reconcile noitem / 404 templates**

* Reference: [Issue 155](https://github.com/gwu-libraries/launchpad/issues/155) 

There is a no items found (404.html error) page. Example http://findit.library.gwu.edu/item/a
Nothing else to test.

Feature: **remove 880-xx prefix shown when there is a non-roman title**

* Reference: [Issue 154](https://github.com/gwu-libraries/launchpad/issues/154) 
* Test Case (live): [2647510](http://findit.library.gwu.edu/item/2647510)
* Test Case (gwfindit-test): [2647510](http://gwfindit-test.wrlc.org/item/2647510)

The page with the arabic title 'al-Ḥikmah al-khālidah' displays. There are no 8xx labels prefixing the arabic text.


Feature: **tweaks for isbn noitem display**

* Reference: [Issue 150](https://github.com/gwu-libraries/launchpad/issues/150) 
* Test Case (live): [isbn/0914004506](http://findit.library.gwu.edu/isbn/0914004506)
* Test Case (gwfindit-test): [isbn/0914004506](http://gwfindit-test.wrlc.org/isbn/0914004506)

The page with the title 'Cognition & Environment' displays. There are no holdings, just brief titles information and an Interlibrary Loan link.

Feature: **exclude AU's location containing 'Campus Use' from CLS eligible items**

* Reference: [Issue 148](https://github.com/gwu-libraries/launchpad/issues/148) 
* Test Case (live): [207002](http://findit.library.gwu.edu/item/207002)
* Test Case (gwfindit-test): [207002](http://gwfindit-test.wrlc.org/item/207002)

The page with the title 'Ambrosianischer Choral. Ambrosian chant' displays. There should not be a Consortium Loan Request.

Feature: **Don't display items from GT with a location of INTERNET**

* Reference: [Issue 147](https://github.com/gwu-libraries/launchpad/issues/147) 
* Test Case (live): [2262190](http://findit.library.gwu.edu/item/2262190)
* Test Case (gwfindit-test): [2262190](http://gwfindit-test.wrlc.org/item/2262190)

The page with the title 'Communications of the ACM' displays. There should not a long list of holdings. There is a Georgetown holding, location GT with a link to the GT library.

Feature: **move hardcoded API baseurl to settings**

* Reference: [Issue 146](https://github.com/gwu-libraries/launchpad/issues/146) 

Nothing to test

Feature: **add ISSN stored in bib_index 022Y field**

* Reference: [Issue 143](https://github.com/gwu-libraries/launchpad/issues/143) 

We later determined that 022Y should NOT be used to expand ISSN search, and decided to remove 022Y from local_settings ISSN list. (Issue 305, m12).

Feature: **Handle periodical holdings with no items** and

Feature: **Display status as "Off site" for all items at location WRLC Center**
* Reference: [Issue 140](https://github.com/gwu-libraries/launchpad/issues/140) 
* Reference: [Issue 137](https://github.com/gwu-libraries/launchpad/issues/137) 
* Test Case (live): [405374](http://findit.library.gwu.edu/item/405374)
* Test Case (gwfindit-test): [405374](http://gwfindit-test.wrlc.org/item/405374)

The page with the title 'Physics' displays. There is a GW Online holding, and a GW Gelman Periodicals holding with a note says all volumes located at WRLC Center. Status says Off-site.

Feature: **accept ISBN copy/pasted which may include extra text**

* Reference: [Issue 129](https://github.com/gwu-libraries/launchpad/issues/129) 
* Test Case (live): [0978846095](http://findit.library.gwu.edu/isbn/0978846095 (cloth : alk.paper))
* Test Case (gwfindit-test): [0978846095](http://gwfindit-test.wrlc.org/isbn/0978846095 (cloth : alk.paper))

The page with the title 'Calder's portraits' displays. (item 884709)

Feature: **Add labels for library_has and recent issues**

* Reference: [Issue 116](https://github.com/gwu-libraries/launchpad/issues/116) 
* Test Case (live): [2262184](http://findit.library.gwu.edu/item/2262184)
* Test Case (gwfindit-test): [2262184](http://gwfindit-test.wrlc.org/item/2262184)

The page with the title 'Asian survey' displays. We decided to eliminate the labels, but we show the library has information and notes for periodicals.

## Release m6_003

Feature: **clean up citation generated from unavailable openurl values**

* Reference: [Issue 183](https://github.com/gwu-libraries/launchpad/issues/183)

No examples available for testing. This was superceded by openurl handling in later milestones anyway.

Feature: **change "Available through ILL" text near ILL links**

* Reference: [Issue 181](https://github.com/gwu-libraries/launchpad/issues/181) 
* Test Case (live): [4158261](http://findit.library.gwu.edu/item/4158261)
* Test Case (gwfindit-test): [4158261](http://gwfindit-test.wrlc.org/item/4158261)

The page with the title 'Biennial exhibition' displays. The Interlibrary loan section on the bottom of the page reads 'Not available anywhere?' and there is a link with this text: 'Request a copy from another library'

Feature: **fix: compensate for bad data: 'OCOLC' is the value**

* Reference: [Issue 177](https://github.com/gwu-libraries/launchpad/issues/177) 
* Test Case (live): [3899803](http://findit.library.gwu.edu/item/3899803)
* Test Case (gwfindit-test): [3899803](http://gwfindit-test.wrlc.org/item/3899803)

There are almost 400 bad data records but only the page with the title 'The faculty in higher education ' displays. The only holding is from UDC Van Ness stacks. (If you click through to Aladin and view the MARC record, there is an 035 tag with the value '(OCoLC)') 

Feature: **fix: CLS rules are not working now**

* Reference: [Issue 176](https://github.com/gwu-libraries/launchpad/issues/176) 
* Test Case (live): [6939030 ](http://findit.library.gwu.edu/item/6939030 )
* Test Case (gwfindit-test): [6939030 ](http://gwfindit-test.wrlc.org/item/6939030 )

The page with the title 'Harry Potter and the deathly hallows' displays. Any holding charged, renewed, lost, due, recalled should not have a Request link for Consortium Loan.

Feature: **fix: remove two-char library prefix from GW temp location names**

* Reference: [Issue 135](https://github.com/gwu-libraries/launchpad/issues/135) 
* Test Case (live): [3181428 ](http://findit.library.gwu.edu/item/3181428 )
* Test Case (gwfindit-test): [3181428 ](http://gwfindit-test.wrlc.org/item/3181428 )

The page with the title 'The choice for Europe' displays. Holdings in GW Gelman Reserves do not have a prefix 'GW:'.

## Release m6_002

Feature: **empty full text links**

* Reference: [Issue 167](https://github.com/gwu-libraries/launchpad/issues/167) 
* Test Case (live): [2246483](http://findit.library.gwu.edu/item/2246483)
* Test Case (gwfindit-test): [2246483](http://gwfindit-test.wrlc.org/item/2246483)

The page with the title 'Encyclopedia of associations.' displays. Only one holding has a Full text online button.

Feature: **bad matches on ISSN = '1'**

* Reference: [Issue 165](https://github.com/gwu-libraries/launchpad/issues/165) 
* Test Case (live): [2274727](http://findit.library.gwu.edu/item/2274727)
* Test Case (gwfindit-test): [2274727](http://gwfindit-test.wrlc.org/item/2274727)

The page with the title 'Federal Register' displays. Only one holding has a Full text online button.
Otherwise this is moot, as the data has been cleaned up.

Feature: **710 marc tag showing in results**

* Reference: [Issue 164](https://github.com/gwu-libraries/launchpad/issues/164) 

_Code revision adjusted use of WorlCat API for added entry names. No examples given for testing._

Feature: **check if AUTHORS list is string**

* Reference: [Issue 163](https://github.com/gwu-libraries/launchpad/issues/163) 

_Code revision added a conditional for verifying if AUTHORS[0] is a string. No examples given for testing._

Feature: **check for index out of range errors**

* Reference: [Issue 162](https://github.com/gwu-libraries/launchpad/issues/162) 

_Code revision used conditionals to handle index out of range errors. No examples given for testing._

Feature: **Don't display Consortium loan available link for GM and GT electronic records**

* Reference: [Issue 161](https://github.com/gwu-libraries/launchpad/issues/161) 
* Test Case (live): [2274727](http://findit.library.gwu.edu/item/2274727)
* Test Case (gwfindit-test): [2274727](http://gwfindit-test.wrlc.org/item/2274727)

The page with the title 'Federal Register' displays. The GT online holding does not have a Request link for Consortium Loan.

Feature: **add 'LI' to library names**

* Reference: [Issue 160](https://github.com/gwu-libraries/launchpad/issues/160) 

_Code revision updated local settings. No examples given for testing._

Feature: **Handle the case when A single voyager GM holding maps into multiple GM z3950 holdings**

* Reference: [Issue 159](https://github.com/gwu-libraries/launchpad/issues/159) 
_Code revision updated single voyager holdings is expanded to accomodate multiple z3950 holdings. No examples given for testing._

Feature: **Don't filter records with no items**

* Reference: [Issue 158](https://github.com/gwu-libraries/launchpad/issues/158) 
_Code revision records with no status, no call number, no link and no recent issues are displayed. No examples given for testing._

Feature: **GM records are displayed with no status and call number**

* Reference: [Issue 157](https://github.com/gwu-libraries/launchpad/issues/157) 
_Code revision. No examples given for testing._

Feature: **Resolve the UnboundLocalError: local variable 'ind1' referenced before assignment**

* Reference: [Issue 156](https://github.com/gwu-libraries/launchpad/issues/156) 
_Code revision. No examples given for testing._

Feature: **Resolve unicode handling in urlencoding for ill link**

* Reference: [Issue 151](https://github.com/gwu-libraries/launchpad/issues/151) 
_Code revision. No examples given for testing. A unicode list of parameters is in the issue comments._

## Release m6_000 (or simply m6)

Feature: **move hardcoded illiad link url to settings**

* Reference: [Issue 152](https://github.com/gwu-libraries/launchpad/issues/152) 
Nothing to test, but the Illiad URL should be in ui.voyager.get_illiad_link

Feature: **list/dict index error**

* Reference: [Issue 149](https://github.com/gwu-libraries/launchpad/issues/149) 
Nothing to test, this was a temporary configuration error.

Feature: **collect and pass openurl data through**

* Reference: [Issue 141](https://github.com/gwu-libraries/launchpad/issues/141)
_No examples to test._

Feature: **360 link / findit url is hard-coded in item template**

* Reference: [Issue 138](https://github.com/gwu-libraries/launchpad/issues/138)
_No examples to test. hard-coded URL path removed_

Feature: **Don't show staff note from subfield x**

* Reference: [Issue 132](https://github.com/gwu-libraries/launchpad/issues/132)
* Test Case (live): [2523102](http://findit.library.gwu.edu/item/2523102)
* Test Case (gwfindit-test): [2523102](http://gwfindit-test.wrlc.org/item/2523102)

The page with the title 'The Radio and electronic engineer.' displays. For GW Gelman Periodicals it will say 'v.47 (1977)-v.54 (1984)' but the subfield x note, 'OK' is not shown.

Feature: **differentiate display of library name from holdings**

* Reference: [Issue 130](https://github.com/gwu-libraries/launchpad/issues/130)
* Test Case (live): [8874709](http://findit.library.gwu.edu/item/8874709)
* Test Case (gwfindit-test): [8874709](http://gwfindit-test.wrlc.org/item/8874709)

The page with the title 'Calder's portraits : a new language.' displays. The font on the institution is bold compared to the font for the location in each institution.

Feature: **update robots.txt to exclude resolver paths**

* Reference: [Issue 125](https://github.com/gwu-libraries/launchpad/issues/125)
_No examples to test. sitemaps_dir added to local_settings template_

Feature: **check for missing/broken image**

* Reference: [Issue 124](https://github.com/gwu-libraries/launchpad/issues/124)
_No examples to test. may have been a browser caching issue. closed as won't fix_

Feature: **add ILL links**

* Reference: [Issue 123](https://github.com/gwu-libraries/launchpad/issues/123)
* Test Case (live): [2260377](http://findit.library.gwu.edu/item/2260377)
* Test Case (gwfindit-test): [2260377](http://gwfindit-test.wrlc.org/item/2260377)

The page with the title 'Annales Islandici posteriorum saeculorum..' displays. The title is a serial, and an ILL request link will be at the bottom of the page. An ILL request link should be displayed when all copies of a monograph are checked out. To test, you have to find a book that has all copies checked out.
