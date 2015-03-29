## Dependencies ##
The binaries from the [download](Downloads) section have all dependencies statically linked in. If you intend on compiling yourself, read the [Dependencies](DocuDependencies) article.

## Program start ##

Tesseract-ocr-unleashed is started by simply calling the executable from a console window.
The single starting parameter available at the moment is "-silent" to start in silent mode, where any prints to the standard output channel are supressed and only the standard error output stays the same:

```
./tesseract-ocr-unleashed -silent
```

## Control Commands ##

| **Name** | **Description** |
|:---------|:----------------|
| [help](Control Command Help) | Print help text. |
| [lang](Control Command Lang) | Set init languages. |
| [path](Control Command Path) | Set path to tessdata folder. |
| [quit](Control Command Quit) | End Tesseract and shut program down. |

## Tesseract Commands ##
These functions are roughly the same as those provided by the TessBaseAPI.

### Pre-Init ###
Functions available before (and after) Tesseract initalization.

| **Name** | **Description** |
|:---------|:----------------|
| [setinputname](Tesseract Command setInputName) | Set name of input file. For training purposes. |
| [setoutputname](Tesseract Command setOutputName) | Set name of output file. For training purposes. |
| [version](Tesseract Command Version) | Print version information. |

### Init ###
Initialization functions.

| **Name** | **Description** |
|:---------|:----------------|
| [init](Tesseract Command init) | Start Tesseract. |
| [initforanalysepage](Tesseract Command initForAnalysePage) | Init only the lang model component of Tesseract. |
| [initlangmod](Tesseract Command initLangMod) | Init only the lang model component of Tesseract.  |

# TODO: from here on #

## Post-Init ##
Functions available only after Tesseract initalization.

| **Name** | **Description** |
|:---------|:----------------|
| [adapttowordstr](DCTadapttowordstr.md) | Applies the given word to the adaptive classifier if possible. |
| [allwordconfidences](DCTallwordconfidences.md) | Returns all word confidences (between 0 and 100) in an array, terminated by -1. |
| [clear](DCTclear.md) | Free up recognition results and any stored image data. |
| [clearadaptiveclassifier](DCTclearadaptiveclassifier.md) | Call between pages or documents etc to free up memory and forget adaptive data. |
| [end](DCTend.md) | Close down tesseract and free up all memory. |
| [getboolvariable](DCTgetboolvariable.md) | Get variable. |
| [getdoublevariable](DCTgetdoublevariable.md) | Get variable. |
| [getintvariable](DCTgetintvariable.md) | Get variable. |
| [getstringvariable](DCTgetstringvariable.md) | Get variable. |
| [getoemstring](DCTgetoemstring.md) | Get last OCR Engine Mode requested. |
| [gettextdirection](DCTgettextdirection.md) | Get text offset and slope. |
| [getunichar](DCTgetunichar.md) | Get string form of the specified unichar. |
| [getvariableasstring](DCTgetvariableasstring.md) | Get value of named variable as a string, if it exists. |
| [getinitlanguagesasstring](DCTgetinitlanguagesasstring.md) | Returns the languages string used in the last valid initialization. |
| [getloadedlanguagesasvector](DCTgetloadedlanguagesasvector.md) | Returns the loaded languages. |
| [getavailablelanguagesasvector](DCTgetavailablelanguagesasvector.md) | Returns the available languages. |
| [getutf8text](DCTgetutf8text.md) | Returns recognized text as UTF8. |
| [gethocrtext](DCTgethocrtext.md) | Returns recognized text as HOCR. |
| [getboxtext](DCTgetboxtext.md) | Returns recognized text as Boxtext. |
| [getunlvtext](DCTgetunlvtext.md) | Returns recognized text as UNLV. |
| [getpagesegmode](DCTgetpagesegmode.md) | Return the current page segmentation mode. |
| [isvalidword](DCTisvalidword.md) | Check whether a word is valid according to Tesseract's language model. |
| [meantextconf](DCTmeantextconf.md) | Returns the (average) confidence value between 0 and 100. |
| [numdawgs](DCTnumdawgs.md) | Return the number of dawgs loaded. |
| [printvariables](DCTprintvariables.md) | Print Tesseract parameters to the given file. |
| [processpages](DCTprocesspages.md) | Recognizes all the pages in the named file. |
| [readconfigfile](DCTreadconfigfile.md) | Read a "config" file containing a set of param, value pairs. |
| [readdebugconfigfile](DCTreaddebugconfigfile.md) | Same as above, but only set debug params from the given config file. |
| [setpagesegmode](DCTsetpagesegmode.md) | Set the current page segmentation mode. |
| [setimage](DCTsetimage.md) | Provide an image for Tesseract to recognize. |
| [set\_min\_orientation\_margin](DCTset_min_orientation_margin.md) | Set the minimum orientation margin. |
| [setvariable](DCTsetvariable.md) | Set the value of an internal parameter. |
| [setdebugvariable](DCTsetdebugvariable.md) | Set the value of an internal debug parameter. |
| [setsourceresolution](DCTsetsourceresolution.md) | Set the resolution of the source image. |
| [setrectangle](DCTsetrectangle.md) | Restrict recognition to a sub-rectangle of the image. |
| [tesseractrect](DCTtesseractrect.md) | Recognize a rectangle from an image. |

## Additional Tesseract-like Commands ##
| **Name** | **Description** |
|:---------|:----------------|
| [gethtmltext](DCTOgethtmltext.md) | Returns HOCR text with added `<html>` and `<body>` tags. |