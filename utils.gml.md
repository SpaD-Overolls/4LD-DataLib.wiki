# What is utils.gml?
``utils.gml`` is a file that adds global functions for use in implementing DataLib.

# General struct functions
## struct_exists(struct, key)
same as ``variable_struct_exists(struct, key)``



## struct_set(struct, key, value)
same as ``variable_struct_set(struct, key, value)``



## struct_get(struct, key, fallback = undefined)
returns the value of ``struct`` at ``key``, or the specified ``fallback`` if ``struct`` doesn't have ``key``


## struct_keys(struct)
same as variable_struct_get_names(struct)

# Stat-related functions
DataLib makes it so the stats are stored within the data entries.

Example of "stats" include "DeathRecord" and "SalvageRecord".
## stat_add(data, stat, value = 1, class = "Character")
adds ``value`` to the ``data``'s ``stat`` field in its stats.

``class`` is used to resolve target data entry if ``data`` is a numeric ID.



## stat_set(data, stat, value = 1, class = "Character")
sets ``data``'s ``stat`` field to ``value``.



``class`` is used to resolve target data entry if ``data`` is a numeric ID.
## stat_get(data, stat, class = "Character", fallback = 0)
returns the ``stat`` of ``data``, or the specified ``fallback`` if ``data`` doesn't have ``stat``

``class`` is used to resolve target data entry if ``data`` is a numeric ID.



# Sticker functions
Stickers are treated as "stats", however DataLib provides specialized functions for working with them for convenience.
## sticker_get(data, prefix = false, global_lookup = true)
retrieves current sticker for ``data``.
``prefix`` is used to specify the sticker type (``false`` = Animatronic sticker, ``true`` = Guard sticker, any string = the sticker of that string's type).

``global_lookup`` is used to determine how a numeric data entry reference is resolved (``true`` = use absolute ID, ``false`` = use relative ID withing ``prefix``'s type array)



## sticker_set(data, value = -1, prefix = false, global_lookup = true)
sets current sticker for ``data`` to ``value``.
``prefix`` is used to specify the sticker type (``false`` = Animatronic sticker, ``true`` = Guard sticker, any string = the sticker of that string's type).

``global_lookup`` is used to determine how a numeric data entry reference is resolved (``true`` = use absolute ID, ``false`` = use relative ID withing ``prefix``'s type array)



# Misc functions
## reset_ai_levels()
sets all AI levels to 0.



## value_or_method(value)
if ``value`` is a method, returns the result of ``value()``, otherwise returns ``value``



## in_group(data, group, class = "Character")
determines if ``data`` consists in ``group``.

``class`` is used to resolve target data entry if ``data`` is a numeric ID.



## is_unlocked(data, class = "Character")
returns ``true`` if the specified ``data`` is unlocked.

``class`` is used to resolve target data entry if ``data`` is a numeric ID.



## unlock_character(data, class = "Character")
unlocks the specified ``data``.

``class`` is used to resolve target data entry if ``data`` is a numeric ID.