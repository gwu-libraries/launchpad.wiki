When fetching a record by bibid in `voyager.get_bib_data` the full MARC record is fetched and parsed with pymarc. The table below represents what data is pulled out and where it goes in the bib_data Python dictionary:

| name                      | marc fields/subfields             | bib_data key |
| ------------------------- | --------------------------------- |------------- |
| Standard Title            | 240                               |              |
| Other Title               | 130, 242, 246, 730, 740, 247      |              |
| Other Authors             | 700, 710, 711                     |              |
| Earlier Title             | 247, 780                          |              |
| Title Changed To          | 785                               |              |
| Copyright Date            | 264$c with 2nd indicator 4        |              |
| Current Frequency         | 310, 321, 362                     |              |
| Publication History       | 362                               |              |
| Series                    | 440, 800, 8a10, 811, 830          |              |
| Subjects                  | 650, 600, 610, 611, 630, 651, 655 |              |
| Description               | 300, 516, 344, 345, 346, 347      |              | 
| In Collection             | 773                               |              |
| Thesis/Dissertation       | 502                               |              |
| Contents                  | 505                               |              |
| Production Credits        | 508                               |              |
| Citation                  | 510                               |              |
| Performers                | 511                               |              |
| Summary                   | 520                               |              |
| Reproduction              | 533                               |              |
| Original Version          | 534                               |              |
| Funding / Sponsors        | 536                               |              |
| System Requirements       | 538                               |              |
| Terms of Usage            | 540                               |              |
| Copyright Information     | 542                               |              |
| Finding Aids              | 555                               |              | 
| Title History             | 580                               |              |
| Source of Description     | 588                               |              |
| Notes                     | 500, 501, 504, 507, 530, 546, 547, 550, 586, 590 | 
| Manufacture Numbers       | 028                               |              |
| Genre                     | 655$a 2nd indicator 4             |              |
| Other Standard Identifier | 024                               |              |
| Publisher Number          | 028                               |              |
| Cataloging Source         | 040                               |              |
| Geographic Area           | 043                               |              |
| OCLC Code                 | 049                               |              |
| DDC                       | 082                               |              |
| Local Cataloging Notes    | 9XX (unclear which ones) _do not use 9xx(mc) _        |              |