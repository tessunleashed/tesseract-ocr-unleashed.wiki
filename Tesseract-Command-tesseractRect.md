## Description ##
Recognize a rectangle from an image and return the result as a string. May be called many times for a single Init. Greyscale of 8 and color of 24 or 32 bits per pixel may be given. Palette color images will not work properly and must be converted to 24 bit. Binary images of 1 bit per pixel may also be given but they must be byte packed with the MSB of the first byte being the first pixel, and a 1 represents WHITE. For binary images set bytes\_per\_pixel=0.

Note that TesseractRect is the simplified convenience interface. For advanced uses, use SetImage, (optionally) SetRectangle, Recognize, and one or more of the Get\*Text functions below.

WARNING: Currently Tesseract OCR has no error checking for this function!

## Synopsis ##

```
tesseractrect [size] [bytes_per_pixel] [bytes_per_line] [left] [top] [width] [height]
```

## Parameters ##
### size ###
Size (in Bytes) of the image you want to submit in the second step.

### other ###
| **Name** | **Type** | **Description** |
|:---------|:---------|:----------------|
| bytes\_per\_pixel | int | Bytes used per pixel. |
| bytes\_per\_line | int | Bytes used per line. |
| left | int | Left margin. |
| top | int | Top margin. |
| width | int | Rectangle width. |
| height | int | Rectangle height. |

## Expected input ##
After submitting the setimage command, submission of the image data is expected. The program reads exactly as many bytes as specified in `size`, so make sure the specified size is correct.

## Possible return outputs ##
### Standard output channel ###
If not in silent mode, the input request prompt is:
```
SubmitImagedata
```

After recognition the recognized text is printed as UTF-8.

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
```