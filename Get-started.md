# Get started
This page will get you started in vsts.

 1. You need an account in [Azure DevOps](https://azure.microsoft.com/en-us/services/devops/)
 1. [Create a new project](#create-a-new-project)
 1. [Clone the repository](#clone-the-repository)
 1. [Setup C# project](#setup-csharp-project)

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

## Setup CSharp project

Start VisualStudio and create a new project.

![devops-new-project-1.png](devops-new-project-1.png)

![devops-new-project-2.png](devops-new-project-2.png)

In this example we use a .Net standard project. You may choose any project you like. 

Right click on the project and select "Manage Nuget Packages"

![devops-new-project-3.png](devops-new-project-3.png)

Search for the SolidCI.Azure nuget package and install it.

![devops-new-project-4.png](devops-new-project-4.png)







