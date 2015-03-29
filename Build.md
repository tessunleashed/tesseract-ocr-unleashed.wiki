
***
## Work in progress: new build process ##

**Currently working on a new automated build process that requires minimal effort to compile this project for any unix system.**


***

_**Note: This is a brief overview. A detailed tutorial will be provided soon.**_

## Windows ##

For building Tesseract-OCR and its dependencies follow these instructions:
http://tesseract-ocr.googlecode.com/svn/trunk/vs2008/doc/overview.html

Building Tesseract-OCR-unleashed on Windows requires Microsoft Visual Studio 2008. Create a project, add all libraries and include directories to compiler and linker, add the code and compile.

## Linux ##

### Dependency build script ###

Note: The download paths change almost daily so please make sure you check those.

In the [download section](Downloads.md) you can find the Linux dependency build script. The script covers the following steps:
  * Download and build for each dependency
  * Copy folders with header files to "include" directory
  * Copy static library files to "lib" directory
The resulting folders can then be used to build Tesseract-OCR-unleashed.

### Project building with Eclipse CDT ###
The simple method is to get [Eclipse CDT](http://www.eclipse.org/cdt/), make a new project, add the source code files and the include and lib folder to the project, then do the following steps:
  * add all librarys to the Linker properties
  * add library search path to your lib directory
  * add each header folder to the C/C++ compiler include properties
  * (optional) set compiler flags (like -UTESSDATA\_PREFIX).