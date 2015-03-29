## Description ##
Applies the given word to the adaptive classifier if possible.
The word must be SPACE-DELIMITED UTF-8 - l i k e t h i s , so it can tell the boundaries of the graphemes and therefore it must be put in quotation marks "l i k e t h i s". Assumes that [SetImage](Tesseract Command setImage)/[SetRectangle](Tesseract Command setRectangle) have been used to set the image to the given word. The mode arg should be PSM\_SINGLE\_WORD or PSM\_CIRCLE\_WORD, as that will be used to control layout analysis. The currently set PageSegMode is preserved. Throws Error if adaption was not possible for some reason.

## Synopsis ##

```
adaptToWordStr [pagesegmode] "[wordstr]"
```

### Example ###

```
adaptToWordStr psm_single_word "t e s s e r a c t"
```

## Parameters ##

### pagesegmode ###

Either psm\_single\_word or psm\_circle\_word.

### wordstr ###

Word you want to add to the classifier.
Must be SPACE-DELIMITED UTF-8 and therefore must be put in quotation marks.

## Possible return outputs ##
### Standard output channel ###

None

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
ErrorAdaptToWordStrFailed
```