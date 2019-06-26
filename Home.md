# SolidCI
Contains tool and patterns to build and package the solid projects. 

![solidci-overview.png](solidci-overview.png)

## Create new package
It should be simple to create a new package. Just do

    git checkout -b SolidCI/1.2.3
    git push --set-upstream origin SolidCI/1.2.3

to create a new package in the _Prerelease_ feed. All the built nuget packages will have a semantic version of _-build00x_ where x increases on each commit. 

## Build a release candidate
Queue a new build with the _SemVer.PreRelease_ variable set to _rc_. This will publish the nuget packages to the _Release_ feed with a semantic version of _-rc00x_ where x increases on each build where the build variable is set. 

## Build a release
Queue a new build with the _SemVer.PreRelease_ variable set to _release_. Nuget packages should be built without any semantic version and pushed to the _Release_ feed.

Merge the branch to master.

## Tools to manage CI pipeline
The project contains powershell scripts that can be used in the build pipeline.

 * Setting correct project versions
 * Adding metadata to dll:s
 * Generating additional code

## Used in the solid projects
* [SolidProxy](https://github.com/aarrgard/solidproxy/wiki)
* [SolidRpc](https://github.com/aarrgard/solidrpc/wiki) 


[Get started](Get-started)
