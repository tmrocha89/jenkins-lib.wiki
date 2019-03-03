# Welcome to the jenkins-lib wiki!


***

### Notice
Please do not use this library on production enviroment, since its in development and the interface may change without previouse notice.

You should only use the release versions.
All relases will have a detail description of:
* what is new and how to use it
* documentation for the new methods
* bugs fixed
* unknown bugs and limitation


***

## Index

1. [[Jenkins Configuration|Jenkins-Configuration]]
2. [[API|API]]
3. [[Very Basic Example|Basic-Example]]
0. Architecture

## Summary
This library will not replace any Jenkins plugin that you may have!
This is only a easier way to develop pipelines and keep them simple as possible, without having to handle with the specific details of some plugins. This is more a facade to some of the most used commands.
More commands will be supported and they intented to be platform indenpendent, so any command that works on windows should have support to run on linux or macOs operative systems.