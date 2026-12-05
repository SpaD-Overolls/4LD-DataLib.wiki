# DataLib
DataLib is a library mod for Five Nights at Frickbear's 3 + Four Layers Down intended to simplify addition of custom content and to increase compatibility between different content mods.

## How does DataLib work?
DataLib creates one global struct (the database) that stores all characters using string keys, and constructs an array intended to mimic vanilla's use of ranges [0-90] for animatronics and [0-201] for characters in general. Numeric IDs for characters added by DataLib start at 300.

DataLib replaces all references to arrays with calls to either its database, or to the array representation of that database.

## How do I make a DataLib mod?
As of right now - you can't, due to DataLib's base functionality being unfinished.


The intended way is to declare your mod and all of its content at the bottom of DataLib's Create event.