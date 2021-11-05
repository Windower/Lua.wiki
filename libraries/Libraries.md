The libraries described here are meant to aid the developer in programming in Lua, since Lua itself is lacking in any form of abstraction and only provides the most rudimentary of functions to work with.

To use a library inside your code, you will need to load it with `require(name)`, where `name` is the name of the library to load. This is usually done at the very top of your file before any other code (although it can be done at any point, even conditionally).

There are two types of libraries. The first type only needs to be loaded and writes content to either existing namespaces or the global namespace. The second type (which is more common) returns its content inside a table and needs to be loaded as such. For example, the `packets` library returns a table with its desired functions, so it needs to be loaded by typing `packets = require('packets')`, and can be used by accessing the newly created `packets` table where all of its functions are stored.

----

## Windower-exclusive Lua libraries

  * [[Actions|Actions Library]] - Wrapper for the FFXI action packet
  * [[Chat|Chat Library]] - Collections of chat-related functions and a table containing chat-specific variables
  * [[Config|Config Library]] - Handles loading/saving of settings XML files in the standard Windower format
  * [[Files|Files Library]] - Wrapper for file input/output
  * [[Functions|Functions Library]] - Adds several functions that facilitate functional programming patterns
  * [[JSON|JSON Library]] - JSON reader/writer
  * [[Lists|Lists Library]] - Adds lists as a data structure
  * [[Logger|Logger Library]] - Adds functions to output to the chat log
  * [[LuaU|LuaU Library]] - A collection of commonly used core libraries
  * [[Maths|Maths Library]] - Facilitates working with numbers
  * [[Matrices|Matrices Library]] - Adds matrix objects and functions to work on them
  * [[Packets|Packets Library]] - Provides an interface for working with packets
  * [[Queues|Queues Library]] - Adds queues as a data structure
  * [[Resources|Resources Library]] - Adds a table containing FFXI-related resources and some functions on them
  * [[Sets|Sets Library]] - Adds sets as a data structure
  * [[Slips|Slips Library]] - Facilitates working with item-slips
  * [[Strings|Strings Library]] - Adds string-related functions
  * [[Tables|Tables Library]] - Adds a table object and several related functions
  * [[Texts|Texts Library]] - Provides an interface for working with text objects
  * [[TimeIt|TimeIt Library]] - Provides timing facilities including a function benchmark
  * [[Vectors|Vectors Library]] - Adds vector objects and functions to work on them
  * [[XML|XML Library]] - XML reader/writer

## Third party libraries

  * [[LuaSocket|LuaSocket Library]] - Provides an interface for network programming ([source](https://github.com/diegonehab/luasocket/))
  * [[LPack|LPack Library]] - Provides binary string packing/unpacking functions ([source](https://github.com/LuaDist/lpack/))
  * [[BitOp|BitOp Library]] - Provides bit manipulation functions ([source](http://bitop.luajit.org/))
  * [[LuaSQLite3|LuaSQLite3 Library]] - Provides an SQLite interface ([source](http://lua.sqlite.org/index.cgi/doc/tip/doc/lsqlite3.wiki))
