This module provides a structure that contains the DOM tree of HTML documents.

-------
## Data.HTML data

```Haskell
data Tag = 
    Tag {
        tagname::String,
        attrs::Attrs,
        children::[Tag]
    } 
    | Text {
        text::String
    }
    |Comment {
        text::String
    }
    deriving Eq
```

The `Tag` data is either an HTML tag or a pure text, or a comment tag. An HTML tag includes tag name, attributes and child tags.


```Haskell
type Attr = (String, String)
type Attrs = [Attr]
```
`Attrs` is a list of key-value tuples to store attributes of a tag.

-----------
## Data.HTML extractors
An extractor is of form 
```Haskell
Tag->Maybe String
````
```Haskell
getTagName::Tag->Maybe String
```
returns the name of the tag. If it's a Text or Comment, returns nothing.

```Haskell
getAttr::String->Tag->Maybe String
```
returns the value of the attribute of a tag. If the tag is Text or Comment, or the tag doesn't have the attribute, returns Nothing.

```Haskell
getContent::Tag->Maybe String
```
returns the Text content of a tag.

-------
## Data.HTML operators
```Haskell
(?>>)::[Tag]->(Tag->Maybe String)->[String]
```
apply an extractor on a list of tags.

```Haskell
(!)::Tag->String->Maybe String
(!) = flip getAttr
```

```Haskell
(!!)::[Tag]->String->[String]
```
returns the attribute values of a list of tags.


