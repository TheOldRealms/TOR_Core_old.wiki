# Table of Content
1. [Introduction and Prerequisites](#introduction-and-prerequisites)
2. [Basic Setup](#basic-setup)

# Introduction and Prerequisites
This tutorial assumes that you have the following for development:
* [Visual Studio 2022](https://visualstudio.microsoft.com/downloads/) (aka version 17.x)
* Mount and Blades 2: Bannerlord, at least version 1.2 (as of Oct. 17, 2023, it's still in beta)
* [Git](https://git-scm.com/downloads) source control
  * Optional: GUI tool for Git (like [sourcetree](https://www.sourcetreeapp.com/) or [gitkraken](https://www.gitkraken.com/)

Some minimal skill in the following will be required:
* Experience coding in Visual Studio, specifically C#
* Know how to and love to play Bannelord!

# Basic Setup

## Clone the repositories
**Download the repos into the {BannerlordRootDirectory}/Modules directory**

The following repos will be required to run the local development environment:
* [TOR Core](https://github.com/TheOldRealms/TOR_Core)
* [TOR Armory](https://github.com/TheOldRealms/TOR_Armory)
* [TOR Environment](https://github.com/TheOldRealms/TOR_Environment)

For further information on cloning a repository in GitHub, this tutorial will help: [Cloning a repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository)

## Test run the setup
In Visual Studio, run TOR_Core/CSharpSourceCode/TOR_Core.sln in debug mode and ensure that the game loads with TOR mod fully working as if it were installed from official channels.