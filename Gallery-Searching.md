>This guide can also be found in Happypanda `Settings -> About -> Search Guide`

#### Constraints
- `" (quote)`, ` (whitespace)`(unless in quotes), `, (comma)`, `: (semi-colon)`, `[ (starting bracket)` and `] (closing bracket)` are **ignored** and not included in the search
- terms and namespaces are separated by ` (white space)` (if not in quotes) and/or a `, (comma)`
- to include *whitespace* you must put the *term* in quotes: `"this is a valid term"`
- to exclude a term, prefix the term with a `- (hyphen)`: `-"i want to exclude this"`

#### Searching
`->` points where the terms will be searched

- `term` => show only galleries with `term` in them `->` (title, artist, language, namespace & tags)
- `-term` => exclude all galleries with `term` in them `->` (title, artist, language, namespace & tags)
- `ns:term` => show only galleries where `term` is in the `ns` namespace in them `->` (namespace & tags)
- `-ns:term` => exclude all galleries where `term` is in the `ns` namespace in them `->` (namespace & tags)
- `ns:[term1, term2, ...]` => equivalent to `ns:term1`, `ns:term2`
- `-ns:[term1, term2, ...]` => equivalent to `-ns:term1`, `-ns:term2`

#### Protips & warnings
- When grouping tags under the same namespace in brackets, excluding tags (`-term`) and including tags (`term`) can both be used:
   + `ns:[term, -term1, term2, ...]` -> equivalent to `ns:term`, `-ns:term1`, `ns:term2`
- `ns:-term` is **NOT** equivalent to `-ns:term`
- You can enchance your search with regex. Regex can be used *anywhere* in your search terms
   + Enable *regex* in settings
- Clicking on the search icon on the search bar will give you more options to search with

#### Special namespaced tags
They work just like normal namespaced tags, meaning that the *constraints* above also apply to them!

- **Reserved** means that it shouldn't be used on your galleries. It **won't** be searched for in your gallery.
- `term` means... well, your term.. what you want to search for.. any kind of characters not in **Constrains** above
- `integer` means that only numbers are allowed

---------------------------------------------------
Namespaced tag(s)|Reserved|Filtered galleries
-------------------|----------|--------------------
 `tag:none`, `tag:null` | Yes | Galleries with **no** namespace & tags set
 `artist:none`, `artist:null` | Yes | Galleries with **no** artist set 
`status:none`, `status:null`|Yes|Galleries with **no** status set
`language:none`, `language:null`|Yes|Galleries with **no** language set
`type:none`, `type:null`|Yes|Galleries with **no** type set
`descr:none`, `descr:null`, `description:none`, `description:null`|Yes|Galleries with **no** description set
`"pub date":none`, `"pub date":null`, `pub_date:none`, `pub_date:null`, `publication:none`, `publication:null`|Yes|Galleries with **no** publication date set
`title:term`|No|Galleries with `term` in their title **OR** has the namespace `title` and tag `term`
`artist:term`|No|Galleries with `term` in their artist **OR** has the namespace `artist` and tag `term`
`language:term`, `lang:term`|No|Galleries with `term` in their language **OR** has the namespace `lang`/`language` and tag `term`
`type:term`|No|Galleries with `term` in their type **OR** has the namespace `type` and tag `term`
`status:term`|No|Galleries with `term` in their status **OR** has the namespace `status` and tag `term`
`descr:term`, `description:term`|No|Galleries with `term` in their description **OR** has the namespace `descr`/`description` and tag `term`
`chapter:integer`, `chapters:integer`|No|Galleries with `integer` chapters **OR** has the namespace `chapter`/`chapters` and tag `integer`
`read_count:integer`, `"read count":integer`|No|Galleries read `integer` times **OR** has the namespace `read_count`/`"read count"` and tag `integer`