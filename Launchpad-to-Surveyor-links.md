This page describes how to create hypertext links on the Launchpad page that would trigger a **search in Surveyor.** The links would be included on some parts of the full bibliographic record display.

The text in the "example" column of the following table would all be prefixed with

> http://surveyor.gelman.gwu.edu/?q=

Optionally, use these codes to represent certain characters:
* %20 space characters
* %22 quote
* %28 left parenthesis
* %29 right parenthesis

| Type of search    | search syntax          | example                         | link |
| ----------------- | ---------------------- |-------------------------------- | ---- |
| Subject           | subjects:"string"      | subjects:"nuclear astrophysics" | [link](http://surveyor.gelman.gwu.edu/?q=subjects:"nuclear astrophysics") |
| Subject           | subjects:"string"      | subjects:"Computer science -- Mathematics" | [link](http://surveyor.gelman.gwu.edu/?q=subjects:"Computer science -- Mathematics") |
| Title             | title:"string"         | title:"Theoretical nuclear physics" | [link](http://surveyor.gelman.gwu.edu/?q=title:"Theoretical nuclear physics") |
| Series Title      | series:"string"        | series:"SpringerBriefs in computer science" | [link](http://surveyor.gelman.gwu.edu/?q=series:"SpringerBriefs in computer science") |
| Author            | author:"string"        | author:"henriette avram" | [link](http://http://surveyor.gelman.gwu.edu/?q=author:"henriette avram") |
| Publisher         | publisher:"string"     | publisher:"random house" |[link](http://surveyor.gelman.gwu.edu/?q=publisher:"random house") |
| Published year    | pubyear:"string"     | pubyear:"2012" |[link](http://surveyor.gelman.gwu.edu/?q=pubyear:"2012") |
| ISBN    | isbn:"string"     | isbn:"1858941458" |[link](http://surveyor.gelman.gwu.edu/?q=isbn:"1858941458") |
| ISSN    | issn:"string"     | issn:"0894-6159" |[link](http://surveyor.gelman.gwu.edu/?q=issn:"0894-6159") |
| Language    | language-id:"string"     | language-id:"rus" |[link](http://surveyor.gelman.gwu.edu/?q=language-id:"rus") |
| Other     |      | but should not use call num on bib record   |  |
| Call Number    | callnumber:"string"     | callnumber:"QA75.A3 v.72 2008" | [link](http://surveyor.gelman.gwu.edu/?q=callnumber:%22QA75.A3%20v.72%202008%22)|

Example page mockup for **Marco Polo : his notebook / by Susan L. Roth**:

| Label             | Value                                                           |
| ----------------- | --------------------------------------------------------------- |
| Author(s):          | [Roth, Susan L.](http://surveyor.gelman.gwu.edu/?q=author:"Roth, Susan L.")|
|  | [Joan G. Sugarman Outstanding Book Award Collection.] (http://surveyor.gelman.gwu.edu/?q=author:"Joan G. Sugarman Outstanding Book Award Collection.")|
| Imprint:          | New York : [Doubleday](http://surveyor.gelman.gwu.edu/?q=publisher:"Doubleday"), 1990. |
| Edition:          | 1st ed. in USA. |
| ISBN:             | [0385265557 (lib. bdg.)](http://surveyor.gelman.gwu.edu/?q=isbn:"0385265557%20%28lib. bdg.%29") |
||[038526495X] (http://surveyor.gelman.gwu.edu/?q=isbn:"038526495X") |
| Subject(s):          | [Polo, Marco, 1254-1323?] (http://surveyor.gelman.gwu.edu/?q=subject:"Polo, Marco, 1254-1323?") | 
| |[China -- Description and travel -- Juvenile literature.] (http://surveyor.gelman.gwu.edu/?q=subject:"China -- Description and travel -- Juvenile literature.") |
Description: | [32] p. : ill., maps ; 23 x 28 cm. |
Summary: | Marco Polo's travels are recorded in an authentic looking diary and scrapbook such as the great explorer might have kept. |
