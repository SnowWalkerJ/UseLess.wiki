## Framework
Under UseLess framework, a crawler consists of a web handler and a data handler. A web handler is responsible for reaching the webpage and extracting data from it, while a data handler is responsible for outputting the data. 

This tutorial needs the following imports:
```Haskell
import Control.Monad (when)
import Control.Monad.Trans (lift)
import Data.Maybe(catMaybes, fromMaybe)
import Network.URI
import Data.HTML
import Data.HTML.Parser (fromURL)
import Data.HTML.Selector (findByTag)
import Data.Crawler
import Data.OCTable
```

----------
### Web handler
First we need a web handler:
```Haskell
handler::OCTableT String IO String
handler = do
    url <- popTaskT                                                   -- get task url from open-close table
    maybeHtml <- lift $ fromURL url                                   -- parse html to Tag tree
    html <- return $ fromMaybe (Text "") maybeHtml                    -- unwrap Maybe
    title <- return $ findByTag "title" html ?>> getContent           -- get title
    newLinks <- return $ findByTag "a" html ?>> getAttr "href"        -- get all the links in the page
    s <- return $ map (takeWhile (\x->x/='#')) $ catMaybes $ map (resolvePath url) newLinks  -- delete the content after "#" of the url, for they belong to the same pages
    sequence_ $ fmap pushTaskT s                                      -- push these new links to the task open-close table
    return $ case title of                                            -- return the parsed data, which is the title of the page
        [] -> ""
        h:_ -> h
```

In many webpages, links are referred to as relative paths. Unfortunately, this version of UseLess isn't able to translate them to absolute paths. So we also need a function to reach the goal.
```Haskell
resolvePath::String->String->Maybe String
resolvePath currentPath targetPath = 
    let currentURI = parseURI currentPath
        targetURI = if isAbsoluteURI targetPath then
                parseURI targetPath
            else
                parseRelativeReference targetPath
     in do
         c <- currentURI
         t <- targetURI
         return $ show $ nonStrictRelativeTo t c
```

-------
### Data handler
In this part, you can do whatever you want to the data the web handler passes to you. Usually, you may want to write them to the database, or directly pass them to other services. As a tutorial, we only print the titles of the pages.

```Haskell
datahandler = \x -> when (x /= "") (print x)    --prints the title when it's not null
```

-------
### Wrap it and run it!
Finally, you need to tell your handlers where to start, which is usually the index page of a website. In this case, I choose the library document index of Haskell. Then you can construct a crawler object and run it.

```Haskell
startURL = "http://downloads.haskell.org/~ghc/latest/docs/html/libraries/"
crawler = Crawler startURL handler datahandler
main = runCrawler crawler
```

**Congratulations!** You just finished your first crawler program with UseLess!