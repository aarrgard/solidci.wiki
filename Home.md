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

## Update .csproj settings.
Before each project is built in the solution there is a task that updates/adds the settings in the .csproj file. In order to set the _Authors_ property just add the following line as build variable(project specific or group)

    csproj.Authors=Authors:Me, myself and I

Since the settings are added as envirinment variables in upper case we cannot use the name of the setting to determine property in the .csproj file(csproj.Authors becomes CSPROJ_AUTHORS). Therefor the part before the first colon is used as name of the property.

## Tools to manage CI pipeline
The project contains powershell scripts that can be used in the build pipeline.

 * Setting correct project versions
 * Adding metadata to dll:s
 * Generating additional code

## Used in the solid projects
* [SolidJson](https://github.com/aarrgard/solidjson/wiki)
* [SolidProxy](https://github.com/aarrgard/solidproxy/wiki)
* [SolidRpc](https://github.com/aarrgard/solidrpc/wiki) 


[Get started](Get-started)
