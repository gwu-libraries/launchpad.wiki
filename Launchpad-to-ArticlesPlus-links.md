This page describes how to create hypertext links on the Launchpad page that would trigger a **search in ArticlesPlus (Summon).** 

The text in the "example" column of the following table has the URL prefix 

> http://gw.summon.serialssolutions.com/search?s.q=

Optionally, the flag that excludes Newspaper Articles could also be added

> s.fvf%5B%5D=ContentType%2CNewspaper+Article%2Ct

Use a plus symbol (+) to represent spacing between search terms.

Optionally, use these codes to represent certain characters:
* %20 space characters
* %22 quote
* %3A colon


| Type of search    | search syntax          | example                         | link |
| ----------------- | ---------------------- |-------------------------------- | ---- |
| Title             | title:"term1+term2"   | title:"envisioning+information" | [link](http://gw.summon.serialssolutions.com/search?s.q=title:"envisioning+information") |
| Author             | author:"name1+name2" | author:"tufte,+edward+r.,+1942" | [link](http://gw.summon.serialssolutions.com/search?s.q=Author:"Tufte+Edward+R.+1942") |
| Subject            | SubjectTerms:"term1+term2" | SubjectTerms:"visual+communication" | [link](http://gw.summon.serialssolutions.com/search?s.q=SubjectTerms:"visual+communication") |
| ISBN               | isbn:"isbnvalue" | isbn:"0961392126" | [link](http://gw.summon.serialssolutions.com/search?s.q=isbn:"0961392126") |
| ISSN               | issn:"issnvalue" | issn:"0004-3249" | [link](http://gw.summon.serialssolutions.com/search?s.q=issn%3A%220004-3249%22) |
| Publication title  | t.publicationtitle:"term1+term2" | t.publicationtitle:"art journal" | [link](http://gw.summon.serialssolutions.com/search?t.publicationtitle=art+journal) |
