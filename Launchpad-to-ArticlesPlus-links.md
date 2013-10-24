This page describes how to create hypertext links on the Launchpad page that would trigger a **search in ArticlesPlus (Summon).** 

The text in the "example" column of the following table would all be prefixed with the URL and a flag that excludes Newspaper Articles.

> http://gw.summon.serialssolutions.com/search?s.fvf%5B%5D=ContentType%2CNewspaper+Article%2Ct&s.q=

Use a plus symbol (+) to represent spacing between search terms.

Optionally, use these codes to represent certain characters:
* %20 space characters
* %22 quote
* %3A colon


| Type of search    | search syntax          | example                         | link |
| ----------------- | ---------------------- |-------------------------------- | ---- |
| Title             | title:"term1+term2"   | title:"envisioning+information" | [link](http://gw.summon.serialssolutions.com/search?s.fvf%5B%5D=ContentType%2CNewspaper+Article%2Ct&s.q=title%3A%22envisioning+information%22) |
| Author             | author:"name1+name2" | author:"tufte,+edward+r.,+1942" | [link](http://gw.summon.serialssolutions.com/search?s.dym=false&s.q=Author:"Tufte+Edward+R.+1942") |
| Subject            | SubjectTerms:"term1+term2" | SubjectTerms:"visual+communication" | [link](http://gw.summon.serialssolutions.com/search?s.q=SubjectTerms%3A%22visual+communication%22)