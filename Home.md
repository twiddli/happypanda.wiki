# Roadmap
In no particular order and is also subject to change. Sometimes I implement things that aren't even on this list! 

I'd love your suggestions!
### Implementations
- Automatic gallery source renaming on edit
- Gallery source organizing (something like how iTunes organizes its files) [#35](https://github.com/Pewpews/happypanda/issues/35)
- Gallery type colors and tags colors [#41](https://github.com/Pewpews/happypanda/issues/41)
    + Ability to choose which type/tag is shown with which color
- Add general key shortcuts
- Include metadata from cbz/cbr archives when importing
- Series namespaces [#28](/pewpews/happypanda/issues/28)
- Advanced duplicate checker
   + Compare image hashes
   + Provide more info about each gallery in the popup
- Gallery pages
- Import gallery metadata from text files in same folder/archive [#32](https://github.com/Pewpews/happypanda/issues/32)
   + Export gallery metadata? [#32](https://github.com/Pewpews/happypanda/issues/32)
- Manage the temp directory so it doesn't become too big
- Import galleries dynamically instead of waiting for all galleries to be prepared [#37](https://github.com/Pewpews/happypanda/issues/38)
- Detect if the detected file/folder is a chapter in a gallery [#39](https://github.com/Pewpews/happypanda/issues/39)
- Advanced duplicate checker
   + Do a similarity check on gallery title and artist `SequenceMatcher from difflib`
   + Do a similarity check on gallery content (images)

### Improvements
- Improve gallery searching
   + Allow namespace & tag excluding
- Provide an easier way of adding chapters
- Gallery metadata window redesign
- Gallery tableview redesign
- Improve auto metadata fetcher 
   + Provide other sources for metadata fetching [#32](https://github.com/Pewpews/happypanda/issues/32)
   + Increase rate of finding galleries by improving methods used to search for a gallery
   + Provide a way to block certain languages [#32](https://github.com/Pewpews/happypanda/issues/32)
   + Show more info when finding more galleries to scrape metadata from [#32](https://github.com/Pewpews/happypanda/issues/32)
- Make the *deleting galleries* process smoother to avoid any lock ups [#35](https://github.com/Pewpews/happypanda/issues/35)
- Improve gallery downloader
  + Optional auto download when pasting link
  + Auto download when a link has been copied to the clipboard
  + Show realtime progress on downloads and other info such as download speed.
  + Import links from file
  + Check existence before downloading [#35](https://github.com/Pewpews/happypanda/issues/35)
- Improve folder monitoring
  + Show a bigger popup when galleries are found within a short amount of time [#37](https://github.com/Pewpews/happypanda/issues/37)


### Things to be enabled in settings
- Option: Rename gallery source
- Option: Scroll to newly added gallery
- Visual Tab: General
- Visual Tab: Style
- Option: Gallery Renamer
- Advanced Tab: Database

### Technical
- Lots of refactoring!
- add tests in beta
   + Use Travis after this

### Far-fetched
- G.e-hentai/Exhentai + other sites -browser for easier gallery downloading