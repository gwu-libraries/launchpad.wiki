## Release: All
Feature: **Launchpad displays non-Roman character sets**. 

* Reference: Django patch applied. [README](https://github.com/gwu-libraries/launchpad/blob/master/README.md) Test Cases: [8876792 ](http://findit.library.gwu.edu/item/8876792 ) French diacritics; [11748640 ](http://findit.library.gwu.edu/item/11748640 ) German diacritics; [7771985](http://findit.library.gwu.edu/item/7771985) Chinese characters.

## Release: m10_002 
Release Date: 01/09/2013 

Summary: Four issues

Feature: **Bug Fix: Return Georgetown records from z39.50 query (Fix error with conditional test)**.

* Reference: [Issue 269](https://github.com/gwu-libraries/launchpad/commit/e4924efb266610644c55134863690034c397fd9d)
Test Case: [7380262](http://findit.library.gwu.edu/item/7380262) returns "From war to democracy : dilemmas of peacebuilding" held by several libraries and includes Georgetown's holdings.

Feature: **Bug Fix: Handle GT / GM holdings for items that have no matching WRLC record**.

* Reference: [Issue 273](https://github.com/gwu-libraries/launchpad/commit/3dd42895d1429745db605a68e296a10e41ad0cf5)
Test Case: [http://findit.library.gwu.edu/item/m2001110](http://findit.library.gwu.edu/item/m2001110) returns the title "Public policy in Asia implications for business and government". This example is a full text online holding held only at George Mason. There should be an Interlibrary Loan link. There should not be an Aladin link nor a CLS Request link. 

Note: The words "Asia" and "implications" may display without any spacing. _This is caused by a problem with the data not having required delimiters_, not with pymarc.

Feature: **Bug Fix: Handle diacritic characters in author fields as well as title fields**.

* Reference: [Issue 274](https://github.com/gwu-libraries/launchpad/commit/58f770b7ecf7ae66edf134581b61a13788643d82)
Test Case: [12280154](http://findit.library.gwu.edu/item/12280154) returns "Des débuts qui comptent", a record with French diacritics in title and author fields.

Feature: **Bug Fix: Handle diacritic characters in ISBN values**.

* Reference: [Issue 275](https://github.com/gwu-libraries/launchpad/commit/b1341715ee228adde16ff891a670325fddf3f750)
Test Case: Same as issue 274 above, [12280154](http://findit.library.gwu.edu/item/12280154). You can't see the Voyager bib_index table here, but the full ISBN value contains diacritics.

## Release: m10_001
Release Date: 12/19/2012

Summary: 13 issues

{ add list, reference, test cases here }

## Release: m9_002
Release Date: 11/29/2012

Summary: Four issues

{ add list, reference, test cases here }

## Release: m9_001
Release Date: 11/13/2012

Summary: 13 issues

{ add list, reference, test cases here }

etcetera