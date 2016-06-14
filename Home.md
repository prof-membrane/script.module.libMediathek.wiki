Welcome to the script.module.libMediathek wiki!

This main use of this script is to fill Kodi add-on folders with entries. It takes care of all the metadata submitted to it and adds them to the new directory.

There are two main ways to create entries with it:

`addEntry(dict)` - This function takes a dict of metadata and creates an entry. 

| Special key | function |
| --- | --- |
| name | name of the entry |
| thumb | thumbnail |
| plot | plot of the entry |
| duration | duration in s |
| type | identifier for "video", "dir" or "nextPage" |
| mpaa | rating |

You can also pass other keys/values by adding an underscore (e.g. "_url"). They will be added to the "plugin://' uri as parameters.

You can also add a list of dicts by calling `addEntries(list)`.