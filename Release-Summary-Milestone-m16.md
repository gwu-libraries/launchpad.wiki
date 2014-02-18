> This page status is: **in progress**. It covers m16_001 and 002.
> Issue numbers enclosed in square brackets [ ] can be tested using casperjs automated scripts (see launchpad-autotest repository).

### Release: m16_002 
Release Date: Approximately February 20, 2014
Minor bug fixes related to m16_001

These issues are related to user interface changes which may be verified through automated testing. 

* **16_002** = [547] . [548] . [549]

### Release: m16_001 
Release Date: Approximately February 18, 2014

These issues are related to user interface changes which may be verified through automated testing. Those marked [000g] verify that a change is present in the git repository.

* **16_001** = [260g] . [407g] . [410g] . [412/423]
* **16_001** = [198] . [227] . [233] . [249] 
* **16_001** = [349] . [356] . [375] . [381] . [386] . [387] . [392] . [399]
* **16_001** = [402] . [406] . [429] . [435] . [473] . [495]
* **16_001** = [508] . [512] . [516] . [518] . [534] . [536] . [538] . [541]

These issues may require manual testing
* **16_001** = 251 . 345 . 352 . 401 . 539 . 540

Feature: **Always show title and bibliographic info to the right of a book jacket thumbnail**. 

* Reference: [Issue 251](https://github.com/gwu-libraries/launchpad/issues/251) and 490
* Test Case (live): [5622951](http://findit.library.gwu.edu/item/5622951)  
* Test Cases (gwfindit-test): [5622951](http://gwfindit-test.wrlc.org/item/5622951) 

The page with this long title displays. The book jacket is displayed at the top left.
Horses / photographs by Michael Eastman ; introductions by Jane Smiley and William H. Gass

Feature: **revisit db client encoding / django patch**. 

* Reference: [Issue 345](https://github.com/gwu-libraries/launchpad/issues/345)

Check wsgi.py.template (and wsgi.py)for proper settings.
```
import os
os.environ.setdefault("DJANGO_SETTINGS_MODULE", "lp.settings")
# Adjust because Voyager in Oracle *requires* ASCII-encoded connections
from django.db.backends.oracle.base import _setup_environment
_setup_environment([
    ('NLS_LANG', '.US7ASCII'),
])
```

Feature: **update URLS.py to handle 10-digit oclc numbers**. 

* Reference: [Issue 352](https://github.com/gwu-libraries/launchpad/issues/352)
Check urls.py for two entries.
```
url(r'^oclc/on(?P<oclc>\d{6,10})$', 'oclc'),
url(r'^oclc/\(OCoLC\)on(?P<oclc>\d{6,10})$', 'oclc'),
```

Feature: **Display black font for all online resource labels for other libraries**. 

* Reference: [Issue 401](https://github.com/gwu-libraries/launchpad/issues/401) and 504
* Test Case (live): [2262190](http://findit.library.gwu.edu/item/2262190)  
* Test Cases (gwfindit-test): [2262190](http://gwfindit-test.wrlc.org/item/2262190)

Page with title "Communications of the ACM" displays. Scroll down, verify AU Only, UDC Only, GT Only, MU Only online resource labels are black font.

Feature: **If item is from WRLC, CLS Eligible is true even if item status has a DUE date**. 

* Reference: [Issue 539](https://github.com/gwu-libraries/launchpad/issues/539) 
* Test Case (live): [1351475](http://findit.library.gwu.edu/item/1351475 )  
* Test Cases (gwfindit-test): [1351475 ](http://gwfindit-test.wrlc.org/item/1351475) 

Page with title "H.L. Menkin" displays. Holdings at WRLC Shared Collections Facility have CLS Request links.

Feature: **Duplicate items should be removed from display**. 

* Reference: [Issue 540](https://github.com/gwu-libraries/launchpad/issues/540) 
* Test Case (live): [1351475](http://findit.library.gwu.edu/item/1351475)  
* Test Cases (gwfindit-test): [1351475](http://gwfindit-test.wrlc.org/item/1351475) 

Page with title "H.L. Menkin" displays. There should be only one holding displayed for American.