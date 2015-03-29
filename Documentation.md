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
| [adapttowordstr](Tesseract Command adaptToWordStr) | Applies the given word to the adaptive classifier if possible. |
| [allwordconfidences](Tesseract Command allWordConfidences) | Returns all word confidences (between 0 and 100) in an array, terminated by -1. |
| [clear](Tesseract Command clear) | Free up recognition results and any stored image data. |
| [clearadaptiveclassifier](Tesseract Command clearAdaptiveClassifier) | Call between pages or documents etc to free up memory and forget adaptive data. |
| [end](Tesseract Command end) | Close down tesseract and free up all memory. |
| [getboolvariable](Tesseract Command getBoolVariable) | Get variable. |
| [getdoublevariable](Tesseract Command getDoubleVariable) | Get variable. |
| [getintvariable](Tesseract Command getIntVariable) | Get variable. |
| [getstringvariable](Tesseract Command getStringVariable) | Get variable. |
| [getoemstring](Tesseract Command getOEMString) | Get last OCR Engine Mode requested. |
| [gettextdirection](Tesseract Command getTextDirection) | Get text offset and slope. |
| [getunichar](Tesseract Command getUniChar) | Get string form of the specified unichar. |
| [getvariableasstring](Tesseract Command getVariableAsString) | Get value of named variable as a string, if it exists. |
| [getinitlanguagesasstring](Tesseract Command getInitLanguageString) | Returns the languages string used in the last valid initialization. |
| [getloadedlanguagesasvector](Tesseract Command getLoadedLanguagesVector) | Returns the loaded languages. |
| [getavailablelanguagesasvector](Tesseract Command getAvailableLanguagesAsVector) | Returns the available languages. |
| [getutf8text](Tesseract Command getUTF8Text) | Returns recognized text as UTF8. |
| [gethocrtext](Tesseract Command getHOCRText) | Returns recognized text as HOCR. |
| [getboxtext](Tesseract Command getBoxText) | Returns recognized text as Boxtext. |
| [getunlvtext](Tesseract Command getUNLVText) | Returns recognized text as UNLV. |
| [getpagesegmode](Tesseract Command getPageSegMode) | Return the current page segmentation mode. |
| [isvalidword](Tesseract Command isValidWord) | Check whether a word is valid according to Tesseract's language model. |
| [meantextconf](Tesseract Command meanTextConf) | Returns the (average) confidence value between 0 and 100. |
| [numdawgs](Tesseract Command numDAWGs) | Return the number of dawgs loaded. |
| [printvariables](Tesseract Command printVariables) | Print Tesseract parameters to the given file. |
| [processpages](Tesseract Command processPages) | Recognizes all the pages in the named file. |
| [readconfigfile](Tesseract Command readConfigFile) | Read a "config" file containing a set of param, value pairs. |
| [readdebugconfigfile](Tesseract Command readDebufConfigFile) | Same as above, but only set debug params from the given config file. |
| [setpagesegmode](Tesseract Command setPageSegMode) | Set the current page segmentation mode. |
| [setimage](Tesseract Command setImage) | Provide an image for Tesseract to recognize. |
| [set\_min\_orientation\_margin](Tesseract Command set_min_orientation_margin) | Set the minimum orientation margin. |
| [setvariable](Tesseract Command setVariable) | Set the value of an internal parameter. |
| [setdebugvariable](Tesseract Command setDebugVariable) | Set the value of an internal debug parameter. |
| [setsourceresolution](Tesseract Command setSourceResolution) | Set the resolution of the source image. |
| [setrectangle](Tesseract Command setRectangle) | Restrict recognition to a sub-rectangle of the image. |
| [tesseractrect](Tesseract Command tesseractRect) | Recognize a rectangle from an image. |

## Additional Tesseract-like Commands ##
| **Name** | **Description** |
|:---------|:----------------|
| [gethtmltext](Tesseractlike Command getHTMLText) | Returns HOCR text with added `<html>` and `<body>` tags. |