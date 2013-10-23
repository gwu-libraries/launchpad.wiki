This page describes how to create hypertext links on the Launchpad page that would trigger a search in Surveyor. The examples listed here would all be prefixed with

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
| ISBN    | isbn:"string"     | isbn:"0123744113 (hbk.)" |[link](http://surveyor.gelman.gwu.edu/?q=isbn:"0123744113%20%28hbk.%29") |
| Other     |      |   |  |
| Call Number    | callnumber:"string"     | callnumber:"QA75.A3 v.72 2008" | [link](http://surveyor.gelman.gwu.edu/?q=callnumber:%22QA75.A3%20v.72%202008%22)|