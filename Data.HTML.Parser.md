This module provides a parser for Data.HTML.Tag

**Note**: This parser is currently inefficient. Parsing the html with this module can cost a lot of CPU calculation.

------------
## Data.HTML.Parser functions

```Haskell
parseHTML::String->Maybe Tag
```
`parseHTML` is a pure function that translates html source to Maybe Tag structure.

```Haskell
fromURL::String->IO (Maybe Tag)
```
`fromURL` reads a URL and tries to get the Tag of that page. Of course this involves `IO` operation.

-----------
### See also:
[Data.HTML](https://github.com/SnowWalkerJ/UseLess/wiki/Data.HTML)