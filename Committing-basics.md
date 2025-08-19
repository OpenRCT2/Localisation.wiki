_This article contain **welcome level** information aimed at persons not familiar with GitHub and general idea of concurrent version systems, as well it descbires purely web-browser based approach, without using intricate command line tools such as `git`._

_For peoples familiar with those, recommended reading materials are [`README.md`](https://github.com/OpenRCT2/Localisation/blob/master/README.md) and [GitHub official forking guide](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/fork-a-repo)_

## Prerequisites

First of all, a user needs to have been created a GitHub account and logged in.

## Forking a repository

A repository ([↗️ Wikipedia](https://en.wikipedia.org/wiki/Repository_(version_control))), in this case [**OpenRCT2/Localisation**](https://github.com/OpenRCT2/Localisation) needs to forked first. Forking refers to creating a copy of repository under individual user (translator's) account, where modifications can be done freely without affecting the repository it has been forked from.

<img width="1123" height="571" alt="Snímek obrazovky z 2025-08-18 18-16-19" src="https://github.com/user-attachments/assets/66850984-6422-4a07-8411-e18c1d3b650e" />

Once the repository is forked, an translator can verify it's presence in the fork by looking in top left corner of the page, which now displays own user name / Localisation, and below displays "Forked from OpenRCT2/Localisation"

<img width="306" height="182" alt="Snímek obrazovky z 2025-08-19 18-05-17" src="https://github.com/user-attachments/assets/9e36fbe4-4fb1-4ffc-8185-770312870487" />

## Branches

The branches refer to copies of given repository or it's fork, residing inside it. For Localisation, the main branch is called `master`. From master branch, translator can create a number of branches, each tackling something else. In usual work-set of established and maintained language, translator only creates one branch based on up-to-date master to apply new strings from last issue. However translator might need to fix a typo in a few already existing lines and thus chooses create another branch from master, where some typo fixes (for example) can be addressed.

<img width="675" height="692" alt="g537" src="https://github.com/user-attachments/assets/f49701b5-a916-4514-a8cb-08645d2c9cbc" />

## Creating a feature branch

To creating a branch in web-browser, once navigated to user's fork as described above, it is neccesary to navigate to branches page, which is done by clicking on "Branches" button:

<img width="812" height="399" alt="Snímek obrazovky z 2025-08-18 18-18-28" src="https://github.com/user-attachments/assets/7b680653-1790-408b-85d2-e622e0bc4f0e" />

Once on branches page, selecting "New branch" will bring up pop-up window prompting to enter branch name. It is wise to use meaningful names of branches, in order not to get confuse one with each other.
<img width="1145" height="304" alt="Snímek obrazovky z 2025-08-18 18-18-52" src="https://github.com/user-attachments/assets/13392b6d-01f1-460d-a8ba-40d798b20e82" />

When the branch is created, translator can simply navigate to a localisation file and choose pencil icon to edit given file:
<img width="1183" height="280" alt="Snímek obrazovky z 2025-08-18 18-21-23" src="https://github.com/user-attachments/assets/c3e84c3d-3698-481f-99bd-6494e4e93415" />

## Committing

Saving changes in context of concurrent version systems is called _**committing**_. It is wise to enter commit title in style used in Localisation repository - using combined language code and description, e.g. `de-DE: Apply #1234` or `cs-CZ: Fix a typo`, as this will later be used for Pull Request title, in usual case when there is only one commit per Pull Request.

<img width="1183" height="280" alt="Snímek obrazovky z 2025-08-18 18-22-39" src="https://github.com/user-attachments/assets/6811942a-3f41-4516-948e-c1f32189fcaf" />

## Pull Request

Once change is committed to a feature branch in forked repository, as described above, a Pull Request (shortened PR) can be opened. The PR is an kind of application translator submits to get changes into the Localisation repository (from which he or she forked before) and thus get them into the resulting game.

<img width="675" height="692" alt="g537_2" src="https://github.com/user-attachments/assets/eefb5090-f0f4-47ea-a924-b79c7f514019" />

To start creating a Pull request, translator navigates to main page of it's fork, and either can choose to "Compare & pull request" or "Contribute"
<img width="922" height="278" alt="Snímek obrazovky z 2025-08-19 19-32-44" src="https://github.com/user-attachments/assets/ddc18ad3-b504-481f-936a-6c7c443e5e64" />

## Review and merge

Once the PR is created, translator needs to patiently wait for one of regular members of OpenRCT2 project to review and merge the PR. This process can take from less than one minute to a few days. Since this is open source project, the maintainers are doing all the work in their spare time, while working full time jobs and providing their families, hence there is no-one waiting 27/7 to accept PRs.

A list of Pull request waiting to be merged can be viewed under [Pull requests tab on OpenRCT2 / Localisation repo](https://github.com/OpenRCT2/Localisation/pulls) page.

<img width="895" height="110" alt="Snímek obrazovky z 2025-08-19 19-44-43" src="https://github.com/user-attachments/assets/8233bd9c-adb9-4c21-a5bc-3ea445101829" />

In case of **extreme luck** and providing PR is well formed and needs no changes, and given there is maintainer currently logged on and working on reviewing an merging, the PR can be merged in order of minutes, which earns the translator a badge on his/hers GitHub profile.

<img width="357" height="181" alt="Snímek obrazovky z 2025-08-19 19-42-16" src="https://github.com/user-attachments/assets/0fc1c992-7375-46cb-bbf2-46cfe1387fc4" />


