## What's this project? ##

This Project is an expansion of Tesseract-OCR.
Please have a look at http://code.google.com/p/tesseract-ocr/ for more information about the Tesseract-OCR project.
Tesseract-OCR-unleashed is a command-line interface implementation.
It unveils the API functions which are usually only available for C++ programmers and offers a command line interface to use most of them.

The target use of this project is to communicate with the input- and output-streams directly with another program, but the use in standard shells is also supported for most functions.

It is possible to directly write image byte data to the input stream and thus avoid any harddrive accesses.

In contrary to the usual Tesseract-OCR packages, you can load the language data first and then recognize several images without further overhead.

Due to the desired high portability, the provided compiled executables already have all dependencies statically linked in.

If you are planning on processing multiple images with tesseract, this project will perform the tesseract operations considerably faster.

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