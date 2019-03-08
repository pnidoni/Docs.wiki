## Setting commands

### Global setting commands
* Get a Global Git username:`git config --global user.name`
* Get a Global Git username:`git config --global user.email`
* Set a Global Git username:`git config --global user.name "Pravin Nidoni"`
* Set a Global Git username:`git config --global user.email "email@example.com"`
### Local setting commands
Change the current working directory to the local repository where you want to configure the name that is associated with your Git commits. Don't use ``--global`` for local.
* Set a Git username:`git config user.name "Pravin Nidoni"`
* Get a local Git username:`git config user.name`

## Tagging commands, for [more info...](https://git-scm.com/book/en/v2/Git-Basics-Tagging)
* To get the tags for the repository use `git tag`
* To get the tags sorted by most recent first `git tag --sort=-creatordate`
* Create lightweight tag with `git tag Lib.1.0.0`
* Creating an annotated tag `git tag -a v1.4 -m "my version 1.4"`
* To push the tag to server `git push origin <tagname>`
* Push multiple tags ``git push origin --tags``
