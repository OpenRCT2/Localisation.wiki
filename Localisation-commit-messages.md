_This article focuses on Commits and Pull requests in OpenRCT2 / Localisation repository. Not to be confused with [🔗 Commit Messages](https://github.com/OpenRCT2/OpenRCT2/wiki/Commit-Messages) in main repository, which aims at committing into the source cpp & h source code._

## Style of messages

### Localisation code first
Commit message and PR title as well should be always start with localisation code (discussed below in way too deep detail), followed by a colon and a space.

### After localisation code
After those, message comes, starting with verb in **present tense** - most often it is "Apply" as in "Apply #1234" - number is the number of the Issue with strings. Otherwise it can be whatever, most common used are "Fix _something_" or "Improve _something_" 

<p align="center">
<i>a most common example "<b>Apply</b>" message:<i/><br/>
<img width="299" height="62" alt="Snímek obrazovky z 2025-08-20 20-31-29" src="https://github.com/user-attachments/assets/2b909855-fbd8-43c3-97fa-3610cc0311dc" />
<p/>

<p align="center">
<i>a examples:<i/><br/>
<img width="645" height="62" alt="Snímek obrazovky z 2025-08-20 20-38-01" src="https://github.com/user-attachments/assets/49bc9918-5d58-418c-83a8-60bf4e5b0bc9" />
<br/>
<img width="402" height="60" alt="Snímek obrazovky z 2025-08-20 20-40-01" src="https://github.com/user-attachments/assets/602c55d2-70bb-4eb1-a803-79c72ba55cfa" />
<br/>
<img width="589" height="62" alt="Snímek obrazovky z 2025-08-20 20-31-40" src="https://github.com/user-attachments/assets/f3f6ea32-9dd6-4311-b215-1d8697b9ae69" />
<p/>

## Overview of language codes

As noted in [🔗 README.md](https://github.com/OpenRCT2/Localisation?tab=readme-ov-file#creating-a-new-language) each language OpenRCT2 is localised into, has it's code created from two letter [🔗 ISO 639](https://en.wikipedia.org/wiki/List_of_ISO_639_language_codes) language code joined with `-` sign to two letter [🔗 ISO 3166-1 alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2) country code. A lot of languages have both part the same, except capitalisation, since the code for the language and a country is the same, for example `nl-NL` for Dutch spoken in the Netherlands, `tr-TR` for Kebab spoken in the Turkey, while some may vary due to ISO naming reasons, such as `cs-CZ` for Czech spoken in the Czech Republic. Lastly, some languages are present in version used in some country, such as `pt-BR`, denoting the Brazilian Portuguese (as opposed to Portugal Portuguese, which is currently not present)