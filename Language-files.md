_This article focuses on topic from translator's point of view._

_Note: this article focuses on .txt language files, which are just one part of localisation of the game into any given language. Second part, [objects files, are described separately](https://github.com/OpenRCT2/Localisation/wiki/Objects-translations)_

## Location

In a playable copy of OpenRCT2, language `.txt` files reside in `data/language` directory, depending on platform and packaging variant used, location may vary:

### Windows

Installed by installer: drive_c\Program Files\OpenRCT2\data\language

### Linux Appimage

Althought Appimage is observably one single file that can be run and seems hard to modify, for purposes of translation it is sufficient to extract it using it's own hidden extraction mechanism.

If downloaded AppImage was not yet made executable:<br/>
`$ chmod +x OpenRCT2.AppImage `

Extraction:<br/>
`$ ./OpenRCT2.AppImage --appimage-extract`

which will create new sub-directory `squashfs-root` in which we can find `usr/share/openrct2/language`<br/>
it is of course possible to simply open preferred GUI file browser over that directory, eg:<br>
`$ nautilus squashfs-root/usr/share/openrct2/language/ `

## Format

_Example of language file:_
```
STR_1402    :Build or move entrance to ride/attraction
STR_1403    :Build or move exit from ride/attraction
STR_1404    :Rotate 90°
STR_1405    :Mirror image
STR_1406    :Toggle scenery on/off (if available for this design)
# some comment commenting something
STR_1407    :{WINDOW_COLOUR_2}Build this…
STR_1408    :{WINDOW_COLOUR_2}Cost: {BLACK}{CURRENCY}
STR_1409    :Entry/Exit Platform
STR_1410    :Vertical Tower
STR_1411    :{STRINGID} in the way
STR_1412    :{WINDOW_COLOUR_3}Data logging not available for this type of ride
STR_1413    :{WINDOW_COLOUR_3}Data logging will start when next {STRINGID} leaves {STRINGID}
STR_1414    :{BLACK}{DURATION}
```
The strings are prefixed with STR_nnnn    : where nnnn denotes number of string. The part to translate is after the colon `:`. 

Parts in curly brackets `{}` denote expansion of variables, in other words the game will substitute them with something meaningful on the run. Translation is not supposed to change anything inside `{}` however localisation can place them anywhere in the sentence where its appropriate.

Some strings are made only of `{}` expressions, most likely there is no need to translate those. Once changes to translation are submitted via PR to Localisation repository, an automated action is performed to check these technical strings. List of strings that are not supposed to be translated can be found inside [translation_check.py](https://github.com/OpenRCT2/Localisation/blob/master/.github/workflows/translation_check.py#L19) , while there exist a [list of exceptions](https://github.com/OpenRCT2/Localisation/blob/master/.github/workflows/suppress_warning.py) , since a few localisations (mostly using something other than latin letters for writing) need to alter these.