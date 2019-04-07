# SolidCI
Contains tool and patterns to build and package projects. 

## Create new package
It should be simple to create a new package. Just do

    git checkout -b SolidCI/1.2.3
    git push --set-upstream origin SolidCI/1.2.3

to create a new package in the "Prerelease" feed.

## Tools to manage CI pipeline
The project contains powershell scripts that can be used in the build pipeline.

 * Setting correct project versions
 * Addeing metadata to dll:s
 * Generating additional code

## Used in the solid projects
* [SolidProxy](https://github.com/aarrgard/solidproxy/wiki)
* [SolidRpc](https://github.com/aarrgard/solidrpc/wiki) 


[Get started](Get-started)
