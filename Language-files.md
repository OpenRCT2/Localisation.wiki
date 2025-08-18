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