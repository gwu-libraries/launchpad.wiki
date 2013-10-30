When fetching a record by bibid in `voyager.get_bib_data` the full MARC record is fetched and parsed with pymarc. The table below represents what data is pulled out and where it goes in the bib_data Python dictionary:

| name                      | marc field specification |
| ------------------------- | ------------------------ |
| Standard Title            | [240](http://gwdev-edsu.wrlc.org/item/62112) |
| Other Title               | [130](http://gwdev-edsu.wrlc.org/item/62520),  [242](http://gwdev-edsu.wrlc.org/item/393873),  [246](http://gwdev-edsu.wrlc.org/item/62580),  [730](http://gwdev-edsu.wrlc.org/item/62154),  [740](http://gwdev-edsu.wrlc.org/item/62112),  [247](http://gwdev-edsu.wrlc.org/item/211111) |
| Other Authors             | [700](http://gwdev-edsu.wrlc.org/item/62111),  [710](http://gwdev-edsu.wrlc.org/item/62114),  [711](http://gwdev-edsu.wrlc.org/item/62790) |
| Earlier Title             | [247](http://gwdev-edsu.wrlc.org/item/211111),  [780](http://gwdev-edsu.wrlc.org/item/82003) |
| Title Changed To          | [785](http://gwdev-edsu.wrlc.org/item/158066), 
| Copyright Date            | 264$c ~~with 2nd indicator 4~~(MC)|
| Current Frequency         | [310](http://gwdev-edsu.wrlc.org/item/65535),  [321](http://gwdev-edsu.wrlc.org/item/65535),  [362](http://gwdev-edsu.wrlc.org/item/65535) |
| Publication History       | [362](http://gwdev-edsu.wrlc.org/item/65535) |
| Series                    | [440](http://gwdev-edsu.wrlc.org/item/62463),  [800](http://gwdev-edsu.wrlc.org/item/62133),  [810](http://gwdev-edsu.wrlc.org/item/62168),  [811](http://gwdev-edsu.wrlc.org/item/62774),  [830](http://gwdev-edsu.wrlc.org/item/62111) |
| Subjects                  | [650](http://gwdev-edsu.wrlc.org/item/62111),  [600](http://gwdev-edsu.wrlc.org/item/62115),  [610](http://gwdev-edsu.wrlc.org/item/62115),  [630](http://gwdev-edsu.wrlc.org/item/62247),  [651](http://gwdev-edsu.wrlc.org/item/62111),  ~~655~~(MC) |
| Description               | [300](http://gwdev-edsu.wrlc.org/item/62111), [516](http://gwdev-edsu.wrlc.org/item/403890), [344](http://gwdev-edsu.wrlc.org/item/13307050), 345, [346](http://gwdev-edsu.wrlc.org/item/13307050),  [347](http://gwdev-edsu.wrlc.org/item/13307896) |
| In Collection             | [773](http://gwdev-edsu.wrlc.org/item/206538), 
| Thesis/Dissertation       | [502](http://gwdev-edsu.wrlc.org/item/63568) |
| Contents                  | [505](http://gwdev-edsu.wrlc.org/item/62139) |
| Production Credits        | [508](http://gwdev-edsu.wrlc.org/item/104131) |
| Citation                  | [510](http://gwdev-edsu.wrlc.org/item/70596) |
| Performers                | [511](http://gwdev-edsu.wrlc.org/item/105118) |
| Summary                   | [520](http://gwdev-edsu.wrlc.org/item/62214) |
| Reproduction              | [533](http://gwdev-edsu.wrlc.org/item/71177) |
| Original Version          | [534](http://gwdev-edsu.wrlc.org/item/75219) |
| Funding / Sponsors        | [536](http://gwdev-edsu.wrlc.org/item/277499) |
| System Requirements       | [538](http://gwdev-edsu.wrlc.org/item/114438) |
| Terms of Usage            | [540](http://gwdev-edsu.wrlc.org/item/528152) |
| Copyright Information     | [542](http://gwdev-edsu.wrlc.org/item/836250) |
| Finding Aids              | [555](http://gwdev-edsu.wrlc.org/item/124229) |
| Title History             | [580](http://gwdev-edsu.wrlc.org/item/82003) |
| Source of Description     | [588](http://gwdev-edsu.wrlc.org/item/78827) |
| Notes                     | [500](http://gwdev-edsu.wrlc.org/item/62112),  [501](http://gwdev-edsu.wrlc.org/item/78474),  [504](http://gwdev-edsu.wrlc.org/item/62111),  [507](http://gwdev-edsu.wrlc.org/item/211752),  [530](http://gwdev-edsu.wrlc.org/item/62354),  [546](http://gwdev-edsu.wrlc.org/item/67469),  [547](http://gwdev-edsu.wrlc.org/item/437869),  [550](http://gwdev-edsu.wrlc.org/item/158066),  [586](http://gwdev-edsu.wrlc.org/item/85470) |
| Manufacture Numbers       | [028](http://gwdev-edsu.wrlc.org/item/101713) |
| Genre                     | 655$a ~~2nd indicator 4~~(MC) |
| Other Standard Identifier | [024](http://gwdev-edsu.wrlc.org/item/63021) |
| Publisher Number          | [028](http://gwdev-edsu.wrlc.org/item/101713) |
| ~~Cataloging Source~~(MC)         | [040](http://gwdev-edsu.wrlc.org/item/62111) |
| Geographic Area           | [043](http://gwdev-edsu.wrlc.org/item/62117) |
| OCLC Code                 | [049](http://gwdev-edsu.wrlc.org/item/62111) |
| DDC                       | [082](http://gwdev-edsu.wrlc.org/item/62112) |
