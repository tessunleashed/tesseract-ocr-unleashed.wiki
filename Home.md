# IMPORTANT: The migration of this project to GitHub is still in process, do not expect anything complete right now! #

## What's this project? ##

This project is an implementation of some of the TessBaseAPI functions for use via command line. In contrary to the classical Tesseract packages it is able to stay active while processing several images and to receive them via the input stream. If you are planning on processing multiple images with tesseract, this project will perform the tesseract operations considerably faster.

## Which operating systems are supported? ##

"Supporting" each OS is impossible due to the little resources this project gets.
The goal is to get the code running on as many systems as possible though!
At the moment, the project has been tested for (32 and 64 bit if not otherwise stated):
- Several Linux distributions including:
  * Debian
  * Ubuntu
  * Fedora 
- Microsoft Windows 7 & 8 (with some limitations)
- MacOS X (64 bit)

## How do i get it? ##

You can use the source code and compile it yourself - ideally using the Makefiles and dependency build script provided - or download a precompiled version. The precompiled versions come with a "no guarantee it works"-warning since some dependencies to C-libraries remain.