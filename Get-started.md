# Get started
This page will get you started in vsts.

 1. You need an account in [Azure DevOps](https://azure.microsoft.com/en-us/services/devops/)
 1. [Create a new project](#create-a-new-project)
 1. [Clone the repository](#clone-the-repository)
 1. [Setup C# projects](#setup-csharp-projects)
 1. [Configure build pipeline](#configure-build-pipeline)
 1. [Push in git](#push-in-git)
 1. [Create feeds](#create-feeds)
 1. [Create build pipeline](#create-build-pipeline)

## Create a new project
Click on the "New project" button:

![devops-create-project-1.png](devops-create-project-1.png)

Enter name of new project and select other settings. This guide and many of the scripts provided only supports Git as a code repository.

![devops-create-project-1.png](devops-create-project-2.png)

## Clone the repository
Select the project and click

    Repos->Files->"Copy clone url to clipboard"

![devops-clone-repo-1.png](devops-clone-repo-1.png)

On your local computer do:

    cd /c/development/devops/
    git clone <url>

## Setup CSharp projects

Start VisualStudio and create a new project.

![devops-new-project-1.png](devops-new-project-1.png)

![devops-new-project-2.png](devops-new-project-2.png)

In this example we use a ".Net standard project". You may choose any project you like. If you have a test project you can use that one. One of the benefits of using the test projects to reference the AzureCI is that the test projects will probably not be packed as an artifact.

Create another ".Net standard project" called "SolidCI".

Right click on the "SolidCI" project and select "Manage Nuget Packages"

![devops-new-project-3.png](devops-new-project-3.png)

Search for the SolidCI.Azure nuget package and install it.

![devops-new-project-4.png](devops-new-project-4.png)

you should now have the setup files in the "SolidCI/Content/Setup" folder

![devops-new-project-5.png](devops-new-project-5.png)

## Configure build pipeline
Open a bash shell at the root of the git repository and create the setup files.

in bash

    touch solidci-powershell-bootstrap.ps1
    touch azure-pipelines.yml
    touch nuget.config

Include the files in the solution and copy the content from the SolidCI/Content/Setup folder.

![devops-configure-pipeline-1.png](devops-configure-pipeline-1.png)
![devops-configure-pipeline-2.png](devops-configure-pipeline-2.png)

## Push in git
Before we add and push the files to the git repo we need to exclude some of the files and folders. Add the following files to the .gitignore file.

    echo ".vs" >> .gitignore
    echo "obj" >> .gitignore
    echo "bin" >> .gitignore

then add files and push them to git.

    git add .
    git commit -m "Intitial commit"
    git push

## Create feeds
Create the two feeds "Released" and "Prereleased"

Make sure that the build service can access the feeds as contributors. ie. if your project is named "SolidProjects" then the "SolidProjects Build Service" should be added as a contributor.

![devops-configure-feed-1.png](devops-configure-feed-1.png)

![devops-configure-feed-2.png](devops-configure-feed-2.png)

## Create build pipeline

Navigate to the 
