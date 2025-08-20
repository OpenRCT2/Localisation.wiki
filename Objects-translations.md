# Translating and local testing

## Overview

As noted in this [wiki's Overview](https://github.com/OpenRCT2/Localisation/wiki/Overview-of-OpenRCT2-repositories-on-GitHub) In objects JSON files, original strings are denoted by `reference-` prefix, translation goes into non-prefixed fields. For example, `"reference-description": "Original text"`, `"description": "Translated text"`
Since structure of files with translations presented in OpenRCT2/Localisation repository is not directly compatible with copy of the game one would run to test and check translations, it is possible to use [Workflow for JSON dump files](https://github.com/OpenRCT2/objects/wiki/Workflow-for-JSON-dump-files) as described in objects repo wiki. 

## Objects and their names

Every translatable object in .json object language file is denoted by it's name. It is possible to display a list of almost all objects available in game, while having "Cheats" icon enabled in settings:

<img width="322" height="170" alt="Snímek obrazovky z 2025-08-19 16-46-24" src="https://github.com/user-attachments/assets/c616f411-9b41-44fe-b499-e84b8760c5ee" />

This opens objects selection, where all currently available objects can be browsed. Note that for purposes of translation, it is wise to disable displaying custom object in upper right corner.

<img width="773" height="418" alt="Snímek obrazovky z 2025-08-19 16-51-56" src="https://github.com/user-attachments/assets/6e3e9592-b161-4022-90af-bd02da959a13" />

In lower right corner can be observed object name, such as `rct2.footpath_surface.queue_blue.parkobj` in the example. Dropping the `.parkobj` suffix reveals name of the object which can be sought in the localisation `.json` file.

Following example shows exempt from objects localisation file:

<img width="353" height="83" alt="Snímek obrazovky z 2025-08-19 17-11-58" src="https://github.com/user-attachments/assets/e1351cf2-6da3-4502-9eae-ca1161954d0a" />

Being brought to life in `pt-BR` localisation:

<img width="773" height="418" alt="Snímek obrazovky z 2025-08-19 16-57-03" src="https://github.com/user-attachments/assets/d6543aea-0e74-4173-92b7-5c4766575663" />


# Pushing translations into Localisation

Translator can create Pull Request the same way as if creating Pull Request for `.txt` file, either using web browser or command line tools.

# Pushing changes from Localisation further

## Differences in merging 

Process of merging translations from this ([OpenRCT2/Localisation](https://github.com/OpenRCT2/Localisation)) repository into main ([OpenRCT2/OpenRCT2](https://github.com/OpenRCT2/OpenRCT2)) is divided into two parts. 
1. For [`data/language`](https://github.com/OpenRCT2/Localisation/tree/master/data/language) directory, translations in `.txt` files are automatically merged into development branch every morning (European time). 
2. For [`objects`](https://github.com/OpenRCT2/Localisation/tree/master/objects) directory, there is no automated process and propagating translations has to be **done manually**.

## Objects data structure

Note that objects definitions are not stored in main repository [OpenRCT2/OpenRCT2](https://github.com/OpenRCT2/OpenRCT2), but reside in their own - [OpenRCT2/objects](https://github.com/OpenRCT2/objects). The OpenRCT2/objects structure is different from [OpenRCT2/Localisation/objects](https://github.com/OpenRCT2/Localisation/tree/master/objects).

The objects directory in Localisation repository consist of files suited for translation, hence there is one file for each language used. 
However in OpenRCT2/objects repository, object definitions are stored per object, meaning one object file has all translation for given object.

##  Workflow

As described above, since it is not possible to simply copy files from **Localisation/objects** repository to **objects** repository, a few easy steps are needed.
- In terminal 
  - obtain a up-to-date local copy of both repositories
    - It is possible using gh command line tool
  - Run scripts from objects repo
    - Currently, since [OpenRCT2/objects pull 402](https://github.com/OpenRCT2/objects/pull/402) there are scripts present in objects repository to assist. Using these scripts as described in pull 402 and as desribed in [objects wiki](https://github.com/OpenRCT2/objects/wiki/Workflow-for-JSON-dump-files) is the way to propagate changes in objects. Only entry-level of knowledge how to use command line is needed.
  - push/pull updated version to github
- In web browser
  - Make a PR

