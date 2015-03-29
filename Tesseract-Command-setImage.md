## Description ##

**IMPORTANT NOTE: This function currently only works on Linux systems because leptonica uses fmemopen() to access the files in memory and Windows does not offer that function.**

Provide an image for Tesseract to recognize.
SetImage clears all recognition results, and sets the rectangle to the full image, so it may be followed immediately by a GetUTF8Text, and it will automatically perform recognition.

## Synopsis ##

```
setimage [size]
```

```
setimage [size] [width] [height] [bytes_per_pixel] [bytes_per_line]
```

## Parameters ##

### size ###
Size (in Bytes) of the image you want to submit in the second step.

### width ###
Image width.

### height ###
Image height.

### bytes\_per\_pixel ###
Bytes per pixel.

### bytes\_per\_line ###
Bytes per line.

## Expected input ##
After submitting the setimage command, submission of the image data is expected. The program reads [size](size.md) bytes, so make sure the specified size is correct.

## Possible return outputs ##
### Standard output channel ###
If not in silent mode, the input request prompt is:
```
SubmitImagedata
```

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
ErrorTesseractCallFailed
```