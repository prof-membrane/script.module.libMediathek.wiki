Welcome to the script.module.libMediathek wiki!

# Documentation of this framework
Note: this applies to a future version. 

This main use of this framework is to provide a simple way to add videos/directories in Kodi add-ons. It takes care of all the metadata submitted to it and adds them to the new directory.

# Add add-on entries 
The main methode to add entries is by calling `addEntries(list)`. This list should have dicts containing your entries (like videos) along with some meta information. There are some special keys which are being used by the framework, starting with an underscore. Those keys are used to pass information like names and thumbnails to Kodi (see table). If you want to add an argument to the `plugin://` uri, create a key without underscore (e.g. ´url´).

## Special Keys
| Special key | Function | Valid expressions | Default |
| --- | --- | --- |
| _name | name of the entry | * | "NO NAME"
| _thumb | thumbnail | * | add-on thumbnail
| _fanart | fanart | * | add-on fanart
| _plot | plot of the entry | * | None |
| _duration | duration in s | * | None |
| _time | time an live event starts (like "12:34") | * | None |
| _type* | specifies entry content | "date","dir","live","nextPage","show","video" | "dir" |
| _mpaa | rating | * | None |

## The `_type` key
The `_type` key is special. It determines the content of your entry. This will influence the way your information is processed. There are two basic content types which will reflect the content of the entry: `dir` and `video`. They won't affect any information you supply. There are subversions which alter some information if you choose to use them.

### Subversions of `dir`
`nextPage`: Sets the `_name` to a translated version ("Next Page", "Nächste Seite", ...)

`show`: Extends the available viewtypes to enable views made for displaying shows

### Subversions of `video`
`date`: adds the value of `_time` ("12:34") to the `_name` ("NAME): "(12:34) NAME"

`episode`: Extends the available viewtypes to enable views made for displaying episodes

`live`: Planned, same as `video`

# End listing process
Just call `endListing()` and the framework will end the listing process. Kodi will start to display your entries after that.

# Logging
Call `log(msg)` with your message you want to print to the "kodi.log". 

# Create A-Z list entries
TODO: populateDirAZ(mode,ignore=[])

# Examples:
Adds two entries to Kodi:
    import libMediathek
    
    libMediathek.log('Starting to add entries')
    list = []
    
    dict = {}
    dict['_name'] = 'First entry (directory)'
    dict['_thumb'] = 'https://wikipedia.de/img/logo.png'
    dict['_type'] = 'dir'
    dict['url'] = 'https://wikipedia.de/'
    dict['mode'] = 'listDir'
    list.append(dict)
    
    dict = {}
    dict['_name'] = 'Second entry (video)'
    dict['_thumb'] = 'https://kodi.tv/wp-content/themes/paradise/Paradise/images/logo.png'
    dict['_type'] = 'video'
    dict['url'] = 'https://somePathToAVideo.com/'
    dict['mode'] = 'play'
    list.append(dict)
    
    libMediathek.addEntries(list)
    
    libMediathek.endListing()
    libMediathek.log('The add-on has finished')
