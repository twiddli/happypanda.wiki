Welcome to the documentation!

Features, settings and stuff will be explained here.

# Table of contents
1. [Gallery Searching](#gallery-searching)

## Gallery Searching
#### Constrains
- `" (qoute)`, ` (whitespace)`(unless in qoutes), `, (comma)`, `: (semi-colon)`, `[ (starting bracket)` and `] (closing bracket)` are *ignored* and not included in the search
- terms and namespaces are separated by ` (white space)` (if not in qoutes) and/or a `, (comma)`
- to include *whitespace* you must put the *term* in qoutes: `"this is a valid term"`
- to exclude, prefix the term with a `- (dash)`

##### Special namespaced tags
- `Reserved` means that it shouldn't be used on your galleries. It **won't** be searched for in your gallery.
- `term` means... well, your term.. what you want to search for..
:Namespaced tag(s):|:Reserved:|:Filtered galleries:|
-------------------|----------|--------------------|
|`tag:none`, `tag:null`|Yes|Galleries with **no** namespace & tags set|
|`artist:none`, `artist:null`|Yes|Galleries with **no** artist set|
|`status:none`, `status:null`|Yes|Galleries with **no** status set|
|`language:none`, `language:null`|Yes|Galleries with **no** language set|
|`type:none`, `type:null`|Yes|Galleries with **no** type set|
|`descr:none`, `descr:null`, `description:none`, `description:null`|Yes|Galleries with **no** description set|
|`"pub date":none`, `"pub date":null`, `pub_date:none`, `pub_date:null`, `publication:none`, `publication:null`|Yes|Galleries with **no** publication date set|
|`title:term`|No|Galleries with **no** namespace & tags set|
|`title:term`|No|Galleries with **no** namespace & tags set|
|`title:term`|No|Galleries with **no** namespace & tags set|

#### Searching
- `term` -> shows only galleries with `term` in them (title, artist, language, namespace & tags)
- `-term` -> excludes all galleries with `term` in them (title, artist, language, namespace & tags)
- `ns:term` -> shows only galleries where `term` is in the `ns` namespace in them (namespace & tags)
- `-ns:term` -> excludes all galleries where `term` is in the `ns` namespace in them (namespace & tags)
- `ns:[term1, term2, ...]` -> equivalent to `ns:term1`, `ns:term2`
- `-ns:[term1, term2, ...]` -> equivalent to `-ns:term1`, `-ns:term2`

#### Tips & tricks and warnings
- When grouping tags under a namespace in brackets, excluding tags (`-term`) and including tags (`term`) can both be used:
- `ns:[term, -term1, term2, ...]` -> equivalent to `ns:term`, `-ns:term1`, `ns:term2`
- `ns:-term` is **NOT** equivalent to `-ns:term`
- You can use one of the *reserved namespaced tag* (see above in *Constrains*) to filter galleries with **no** *tags/artist/status/language/description/type/pub_date.* They work just like regular *namespaced tags*
- You can enchance your search with regex. Regex can be used anywhere in your search terms.