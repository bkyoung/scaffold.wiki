# Scaffold
The goal of scaffold is to streamline the initialization of a project, to remove the friction and get to writing the interesting parts sooner, before the brilliant idea leaks from our brain.  We find that we tend to reach for the same libraries for particular tasks, and generally tend to structure our projects the same way.  Being inclined to our particular brand of laziness as we are, it makes perfect sense in our minds to spend hours writing a tool to save us minutes of drudgery every once in a while.

Scaffold is a command-line tool inspired by utilities such as [gk](https://github.com/kujtimiihoxha/gk) and [kit](https://github.com/GrantZheng/kit), but also [boilr](https://github.com/tmrts/boilr).

## Features
Currently, scaffold can:
* initialize a new go project
  * optionally initialize go modules
  * optionally create a new remote repository for the project (github/github enterprise)
    * link the local project to the remote
    * select a license
