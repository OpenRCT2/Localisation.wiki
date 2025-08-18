# Translating and local testing

## Overview

As noted in this [wiki's Overview](https://github.com/OpenRCT2/Localisation/wiki/Overview-of-OpenRCT2-repositories-on-GitHub) In objects JSON files, original strings are denoted by `reference-` prefix, translation goes into non-prefixed fields. For example, `"reference-description": "Original text"`, `"description": "Translated text"`
Since structure of files with translations presented in OpenRCT2/Localisation repository is not directly compatible with copy of the game one would run to test and check translations, it is possible to use [Workflow for JSON dump files](https://github.com/OpenRCT2/objects/wiki/Workflow-for-JSON-dump-files) as described in objects repo wiki. 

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

