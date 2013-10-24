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

Example page mockup for **Marco Polo : his notebook / by Susan L. Roth**:

| Label             | Value                                                           |
| ----------------- | --------------------------------------------------------------- |
| Author(s):          | [Roth, Susan L.](http://gw.summon.serialssolutions.com/search?s.q=Author:"Roth,+Susan")|
|  | [Joan G. Sugarman Outstanding Book Award Collection.] (http://gw.summon.serialssolutions.com/search?s.q=author:"Joan+G.+Sugarman+Outstanding+Book+Award+Collection.")|
| Imprint:          | New York : [Doubleday](http://surveyor.gelman.gwu.edu/?q=publisher:"Doubleday"), 1990. |
| Edition:          | 1st ed. in USA. |
| ISBN:             | [0385265557 (lib. bdg.)](http://surveyor.gelman.gwu.edu/?q=isbn:"0385265557%20%28lib. bdg.%29") |
||[038526495X] (http://surveyor.gelman.gwu.edu/?q=isbn:"038526495X") |
| Subject(s):          | [Polo, Marco, 1254-1323?] (http://surveyor.gelman.gwu.edu/?q=subject:"Polo, Marco, 1254-1323?") | 
| |[China -- Description and travel -- Juvenile literature.] (http://surveyor.gelman.gwu.edu/?q=subject:"China -- Description and travel -- Juvenile literature.") |
Description: | [32] p. : ill., maps ; 23 x 28 cm. |
Summary: | Marco Polo's travels are recorded in an authentic looking diary and scrapbook such as the great explorer might have kept. |
