## Description ##

Recognizes all the pages in the named file, as a multi-page tiff or list of filenames, or single image, and gets the appropriate kind of text according to parameters: tessedit\_create\_boxfile, tessedit\_make\_boxes\_from\_boxes, tessedit\_write\_unlv, tessedit\_create\_hocr. Calls ProcessPage on each page in the input file, which may be a multi-page tiff, single-page other file format, or a plain text list of images to read. If tessedit\_page\_number is non-negative, processing begins at that page of a multi-page tiff file, or filelist. The text is returned in text\_out. Returns false on error. If non-zero timeout\_millisec terminates processing after the timeout on a single page. If non-NULL and non-empty, and some page fails for some reason, the page is reprocessed with the retry\_config config file. Useful for interactively debugging a bad page.

## Synopsis ##

```
processpages [filename] [retry_config] [timeout_millisec]
```

## Parameters ##

### filename ###

Name of the file you want to process. May be a multi-page tiff, single-page other file format, or a plain text list of images to read.

### retry\_config ###

File name of the config file for retry.

### timeout\_millisec ###

If non-zero timeout\_millisec terminates processing after the timeout on a single page. If non-NULL and non-empty, and some page fails for some reason, the page is reprocessed with the retry\_config config file.


## Possible return outputs ##
### Standard output channel ###

Returns tesseract output as plain text.

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
ErrorTesseractCallFailed
```