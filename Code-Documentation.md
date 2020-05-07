## Netscape Bookmarks File Parser

The parser analyzes the file line by line and uses recursion to get the bookmark folder tree

The entire parse is inside of __init__.py. 
All the variables, functions and classes are inside of it

### Classes

#### The NetscapeBookmarkFile class

Represents the Netscape Bookmark File.
It's attributes are:
```python
html            # the bookmark file in a string
bookmarks       # BookmarkFolder object containing the bookmark tree
non_parsed      # lines of the file that haven't been parsed
doc_type        #\
http_equiv_meta # \ header info of the bookmark file
content_meta    # /
title           #/ 
```

The only method is `parse_file()`, that is automatically called,
except when `parse_automatically == False`

#### The BookmarkItem class

Represents an item in the bookmarks. An item can be a folder
or an entry (shortcut, feed or web slice).
It's attributes are:
```python
num                 # the position of the item in the folder it's in
add_date_unix       # the creation date of the item in unix time
last_modified_unix  # the creation date of the item in unix time
parent              # the parent folder of the item. Just the root folder have this equal None
name                # name of the item
```

The BookmarkItem is a data class (introduced in Python 3.7). It doesn't have any method

#### The BookmarkFolder class

Represents an folder in the bookmarks. It's subclass of BookmarkItem.
It's attributes are:
```python
personal_toolbar    # true if the folder is the bookmarks toolbar
items               # list that contains all items inside this folder
children            # list that contains all subfolders inside this folder
entries             # list that contains all entries (shortcuts) inside this folder
```

Also a data class. Doesn't have any methods

### The BookmarkEntry class

Represents an entry (shortcut) in the bookmarks. It's subclass of BookmarkItem.
It's attributes are:
```python
href                # link to the web page (or anything alike) of the entry
last_visit_unix     # date when the web paged was last visited, in unix time
private             # equals to the PRIVATE attribute
tags                # tags of this entry, if present
icon_url_fake       # true if the ICON_URI attribute start with fake-favicon-uri.
icon_url            # the favicon url if icon_url_fake is false and the attribute ICON_URI is present
icon_base64         # the favicon encoded in base64. Commonly is a png image. The string here can be really big
feed                # true if the attribute FEED  is present. Legacy support for feeds
web_slice           # true if the attribute WEBSLICE is present. Legacy support for web slices
comment             # comment of the entry if present
```

Also a data class. Doesn't have any any methods.

### The BookmarkFeed class

Represents a Feed in the bookmarks. It's subclass of BookmarkEntry.
It's attributes are:
```python
feed        # overrides super and its value is True
feed_url    # feed url
```

Also a data class. Doesn't have any methods. This is for legacy support

### The BookmarkWebSlice class

Represents an Web Slice in the bookmarks. It's a subclass of BookmarkEntry.
It's attributes are:
```python
web_slice           # overrides super and its value is True
is_live_preview     # same value of the attribute ISLIVEPREVIEW
preview_size        # the preview size in the attribute PREVIEWSIZE. It's a string
```

Also a data class. Doesn't have any methods. This is for legacy support

## Variables

````python
warning     # the warning present in the Netscape Bookmark Files, variable not used
non_parsed  # dictionary that contains all file lines not parsed, it's synchronized with non_parsed of the NetscapeBookmarksFile class
````

## Functions

#### `attribute_finder(inside: str) -> dict`

Get attributes and its values from the tag content (just attributes) and returns them
a=in a dictionary

Ex:
```python
tag = '<A ATTRIBUTE="value">text</A>'
inside = ' ATTRIBUTE="value"'    
attribute_finder(inside) -> {'ATTRIBUTE': 'value'}
``` 

#### `doc_type(tag: str):`

Handles the `!DOCTYPE` tag, verifying if it matches the expected. Prints a
warning if doesn't. Returns the content of `!DOCTYPE`

Ex:
```python
tag = '<!DOCTYPE NETSCAPE-Bookmark-file-1>'
doc_typer(tag) -> 'NETSCAPE-Bookmark-file-1'
```

#### `folder(tag: str):`

Handles `H3` tags, that represents folders. It'll create a BookmarkFolder object
and fill some variables with the `H3` tag's info, like name and add date.
Returns the BookmarkFolder created

Ex:
```python
tag = '<DT><H3 ADD_DATE="1530184751">Folder</H3>'
folder(tag) -> BookmarkFolder(add_date_unix=1530184751, name='Folder')
```

#### `entry(tag: str, comment='')`

Handles the `A` tags, that represents, commonly, shortcuts and their comments.
It'll create a BookmarkEntry (or subclasses: BookmarkFeed or BookmarkWebSlices, rare) and
fill some variables with the `A` tag's info, like name, href and comment. Returns
the created BookmarkEntry (or subclass) 

Ex:
```python
tag = '<DT><A HREF="http://www.google.com" ADD_DATE="1471007115">Google</A>'
comment = 'Google!'
entry(tag, comment) -> BookmarkEntry(href='https://www.google.com', add_date_unix=1471007115, name=Google, comment='Google!')
```

#### `item_handler(line: int, a_tag: str, dd_tag: str = ''):`

Handles items and their comments, `A` and `DD` tag respectively. Verifies if
a_tag contains the opening and the closing of the `A` tag, if doesn't, an warning
is printed, extracts the comment of the `DD` tag and calls `entry()`, returning
the object returned. The line argument is used for the warning

Ex:
```python
line = 56
a_tag = tag = '<DT><A HREF="http://www.google.com" ADD_DATE="1471007115">Google</A>'
dd_tag = '<DD>Google!'
item_handler(line, a_tag, dd_tag) -> BookmarkEntry(href='https://www.google.com', add_date_unix=1471007115, name=Google, comment='Google!')
```

#### `folder_handler(line: int, h3_tag: str, body: list):`

Handles folder and their tree. Verifies if the `H3` tag has its opening and closing,
calls `folder(h3_tag)` and process the body. The body processing is recursive.
Items inside the folder are transformed in BookmarkEntry (or subclass), by calling
item_handler, subfolder have their body verified for closing tag `<\DL><p>`,
if it isn't found an Exception will be raised, because the bookmarks file doesn't
have the same number of `<DL><p>` and `</DL><p>`, that wrap a folder body, after,
calls itself recursively. It's responsible for filling the `num`, `parent`, `items`,
`entries` and `children` in the BookmarkEntry and BookmarkFolder objects. Return a
BookmarkFolder object with every possible variable filled, and the folder tree inside
of the items, entries and children lists

Ex:
```python
line = 52
h3_tag = '<DT><H3 ADD_DATE="1530184751">Folder</H3>'
body = ['<DL><p>', '<DT><A HREF="http://www.google.com" ADD_DATE="1471007115">Google</A>', '</DL><p>']
folder_handler(line, h3_tag, body) -> BookmarkEntry(href='https://www.google.com', add_date_unix=1471007115, name=Google, comment='Google!', items=[BookmarkEntry(href='https://www.google.com', add_date_unix=1471007115, name=Google, comment='Google!')], entries=[BookmarkEntry(href='https://www.google.com', add_date_unix=1471007115, name=Google, comment='Google!')])
```

#### `parse(netscape_bookmarks_file: NetscapeBookmarksFile)`

Responsible to start the parsing process. It gets the metadata and verifies if it's
a valid Netscape Bookmarks File. If not, an Exception is raised. Also gets the `H1`
tag's content and make a fake `H3` tag with it, calling `folder_handler()` passing
the fake `H3` tag and the entire body of the root bookmarks folder. Returns the
NetscapeBookmarksFile parsed
