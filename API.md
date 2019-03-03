# API


## Compilers
Tools that you use to compile your software
### MsBuildBuilder
MsBuilder Compiler.

You can build you command step by step and at the end run it.


***

## Database
### MySqlDatabase
MySQL database. Initial this will be use to backup and restore your database and/or tables.

In the future we'll add the support to compare database schemas and backup to the cloud.

***

## Package Managers
To install or update dependencies of your software.
### ComposerPackageManager
PHP Composer.phar hadler.

### NugetPackageManager
Nuget handler for .Net projects.

***

## Platform Runners
This is where your commands will be executed.
I must choose the right runner for your platform.
### WindowsPlatformRunner
Used for Windows OS.
By default it is using the bat command. Powershell will be supported in the future.