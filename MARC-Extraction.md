When fetching a record by bibid in `voyager.get_bib_data` the full MARC record is fetched and parsed with pymarc. The table below represents what data is pulled out and where it goes in the bib_data Python dictionary:

| name                      | marc field specification |
| ------------------------- | ------------------------ |
| Standard Title            | [240](http://findit.library.gwu.edu/item/62112) |
| Other Title               | [130](http://findit.library.gwu.edu/item/62520),  [242](http://findit.library.gwu.edu/item/393873),  [246](http://findit.library.gwu.edu/item/62580),  [730](http://findit.library.gwu.edu/item/62154),  [740](http://findit.library.gwu.edu/item/62112),  [247](http://findit.library.gwu.edu/item/211111) |
| Other Authors             | [700](http://findit.library.gwu.edu/item/62111),  [710](http://findit.library.gwu.edu/item/62114),  [711](http://findit.library.gwu.edu/item/62790) |
| Earlier Title             | [247](http://findit.library.gwu.edu/item/211111),  [780](http://findit.library.gwu.edu/item/82003) |
| Title Changed To          | [785](http://findit.library.gwu.edu/item/158066), 
| Copyright Date            | 264$c with 2nd indicator 4 |
| Current Frequency         | [310](http://findit.library.gwu.edu/item/65535),  [321](http://findit.library.gwu.edu/item/65535),  [362](http://findit.library.gwu.edu/item/65535) |
| Publication History       | [362](http://findit.library.gwu.edu/item/65535) |
| Series                    | [440](http://findit.library.gwu.edu/item/62463),  [800](http://findit.library.gwu.edu/item/62133),  [810](http://findit.library.gwu.edu/item/62168),  [811](http://findit.library.gwu.edu/item/62774),  [830](http://findit.library.gwu.edu/item/62111) |
| Subjects                  | [650](http://findit.library.gwu.edu/item/62111),  [600](http://findit.library.gwu.edu/item/62115),  [610](http://findit.library.gwu.edu/item/62115),  [630](http://findit.library.gwu.edu/item/62247),  [651](http://findit.library.gwu.edu/item/62111),  655 |
| Description               | [300](http://findit.library.gwu.edu/item/62111),  [516](http://findit.library.gwu.edu/item/403890),  [344](http://findit.library.gwu.edu/item/13307050),  345 [346](http://findit.library.gwu.edu/item/13307050),  [347](http://findit.library.gwu.edu/item/13307896) |
| In Collection             | [773](http://findit.library.gwu.edu/item/206538), 
| Thesis/Dissertation       | [502](http://findit.library.gwu.edu/item/63568) |
| Contents                  | [505](http://findit.library.gwu.edu/item/62139) |
| Production Credits        | [508](http://findit.library.gwu.edu/item/104131) |
| Citation                  | [510](http://findit.library.gwu.edu/item/70596) |
| Performers                | [511](http://findit.library.gwu.edu/item/105118) |
| Summary                   | [520](http://findit.library.gwu.edu/item/62214) |
| Reproduction              | [533](http://findit.library.gwu.edu/item/71177) |
| Original Version          | [534](http://findit.library.gwu.edu/item/75219) |
| Funding / Sponsors        | [536](http://findit.library.gwu.edu/item/277499) |
| System Requirements       | [538](http://findit.library.gwu.edu/item/114438) |
| Terms of Usage            | [540](http://findit.library.gwu.edu/item/528152) |
| Copyright Information     | [542](http://findit.library.gwu.edu/item/836250) |
| Finding Aids              | [555](http://findit.library.gwu.edu/item/124229) |
| Title History             | [580](http://findit.library.gwu.edu/item/82003) |
| Source of Description     | [588](http://findit.library.gwu.edu/item/78827) |
| Notes                     | [500](http://findit.library.gwu.edu/item/62112),  [501](http://findit.library.gwu.edu/item/78474),  [504](http://findit.library.gwu.edu/item/62111),  [507](http://findit.library.gwu.edu/item/211752),  [530](http://findit.library.gwu.edu/item/62354),  [546](http://findit.library.gwu.edu/item/67469),  [547](http://findit.library.gwu.edu/item/437869),  [550](http://findit.library.gwu.edu/item/158066),  [586](http://findit.library.gwu.edu/item/85470) |
| Manufacture Numbers       | [028](http://findit.library.gwu.edu/item/101713) |
| Genre                     | 655$a 2nd indicator 4 |
| Other Standard Identifier | [024](http://findit.library.gwu.edu/item/63021) |
| Publisher Number          | [028](http://findit.library.gwu.edu/item/101713) |
| Cataloging Source         | [040](http://findit.library.gwu.edu/item/62111) |
| Geographic Area           | [043](http://findit.library.gwu.edu/item/62117) |
| OCLC Code                 | [049](http://findit.library.gwu.edu/item/62111) |
| DDC                       | [082](http://findit.library.gwu.edu/item/62112) |
