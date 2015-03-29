## Description ##

Free up recognition results and any stored image data, without actually freeing any recognition data that would be time-consuming to reload. Afterwards, you must call [SetImage](Tesseract Command setImage) or [TesseractRect](Tesseract Command tesseractRect) before doing any Recognize or Get operation.

## Synopsis ##

```
clear
```

## Parameters ##
None

## Possible return outputs ##
### Standard output channel ###
None

### Standard error channel ###
```
ErrorNotInitialized
```