This page describes how to build the simage libraries for Coin 3D on the Windows 7/8/10 operating system.

## Table of Contents
- [Build Dependencies](#build-dependencies)
- [Environment Variables](#environment-variables)
- [Download the Source](#download-the-source)
  * [Use the Magic Lantern Branch](#use-the-magic-lantern-branch)
- [Build the simage Libraries](#build-the-simage-libraries)
- [Build the simage Documentation](#build-the-simage-documentation)
- [Install the Coin Libraries](#install-the-coin-libraries)

-----

## Build Dependencies
Install the required tools and development libraries:

* **Git for Windows**: https://git-for-windows.github.io/. The current version tested with these instructions is 2.13.3.
* **Microsoft Visual Studio 2010** is installed with _Service Pack 1_ applied.
* **Doxygen**: http://www.stack.nl/~dimitri/doxygen/download.html#srcbin

## Environment Variables
### COINDIR Environment Variables
Set the COINDIR variable to the installation directory for Coin3D-simage. For these instructions, use C:\Coin3D.

## Download the Source
The Wizzer Works Coin 3D source code resides on Github (https://github.com/coin3d/Coin3D-simage). It is in a Git repository and the following instructions can be used to retrieve the source.

In the Git Bash Window, run:

~~~~
cd <workarea>
git clone git@github.com:coin3d/Coin3D-simage.git coin3d-simage-code
~~~~

A ***coin3d-simage-code*** project will be created in the <workarea> directory.

### Use the Magic Lantern Branch
Note that, unlike the Coin3D git repository, the simage source does not supply a "magiclantern" branch (since no modifications to Magic Lantern are required).

Note that the master branch contains the source from the original simage v1.7.0 tar package. The master branch will not be modified unless it is necessary to be maintained (i.e. bug fixes) outside the scope of Magic Lantern.

## Build the simage Libraries
Build the simage libraries using the simage1 Solution:

* Visual Studio 2010 Solution : *<workarea>/coin3d-simage-code/build/msvc10/simage1.sln*

The library components that are built (using **simage1** project) include 

Library | Directory Location | Component 
------- | ------------------ | ---------
_**simage1s.lib**_ | _"<workarea>/coin3d-simage-code/build/msvc10"_ | simage library (Release) 
_**simage1sd.lib**_ | _"<workarea>/coin3d-simage-code/build/msvc10"_ | simage library (Debug) 
_**simage1.dll**_ | _"<workarea>/coin3d-simage-code/build/msvc10"_ | simage library (Release DLL) 
_**simage1d.dll**_ | _"<workarea>/coin3d-simage-code/build/msvc10"_ | simage library (Debug DLL) 

## Build the simage Documentation
To generate the simage documentation, do the following:

~~~~
Use the **simage_docs** project provided by the simage1 Solution.
~~~~

## Install the Coin Libraries
To install the library, header files and documentation, do the following:

~~~~
mkdir %COINDIR%
Use the **simage1_install** project provided by the coin3 Solution.
~~~~

The libraries will be installed in *%COINDIR%\lib*. The DLLs will be installed in "%COINDIR%\bin". The header files will be installed in the *%COINDIR%\include* directory. HTML pages are populated in the *$COINDIR%\doc\coin\html* directory.