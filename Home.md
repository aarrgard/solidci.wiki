# SolidCI
Contains tool and patterns to build and package the solid projects. 

![solidci-overview.png](solidci-overview.png)

## Create new package
It should be simple to create a new package. Just do

    git checkout -b SolidCI/1.2.3
    git push --set-upstream origin SolidCI/1.2.3

to create a new package in the "Prerelease" feed.

## Release the new package
Queue a new build with the _ReleaseType_ variable set to _release_. Merge the branch to master.

## Tools to manage CI pipeline
The project contains powershell scripts that can be used in the build pipeline.

 * Setting correct project versions
 * Adding metadata to dll:s
 * Generating additional code

## Used in the solid projects
* [SolidProxy](https://github.com/aarrgard/solidproxy/wiki)
* [SolidRpc](https://github.com/aarrgard/solidrpc/wiki) 


[Get started](Get-started)
