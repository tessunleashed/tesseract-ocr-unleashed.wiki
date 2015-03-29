## Description ##

Set the current page segmentation mode. Defaults to PSM\_SINGLE\_BLOCK. The mode is stored as an IntParam so it can also be modified by [ReadConfigFile](Tesseract Command readConfigFile) or [SetVariable](Tesseract Command setVariable)("tessedit\_pageseg\_mode", mode as string).

## Synopsis ##

```
setpagesegmode [pagesegmode]
```

## Parameters ##

### pagesegmode ###

Your desired page segmentation mode.
Currently implemented:

| ` PSM_OSD_ONLY ` | Orientation and script detection only. |
|:-----------------|:---------------------------------------|
| ` PSM_AUTO_OSD ` | Automatic page segmentation with orientation and script detection. (OSD)|
| ` PSM_AUTO_ONLY ` | Automatic page segmentation, but no OSD, or OCR. |
| ` PSM_AUTO ` | Fully automatic page segmentation, but no OSD. |
| ` PSM_SINGLE_COLUMN ` | Assume a single column of text of variable sizes. |
| ` PSM_SINGLE_BLOCK_VERT_TEXT ` | Assume a single uniform block of vertically aligned text. |
| **` PSM_SINGLE_BLOCK `** | Assume a single uniform block of text. (**Default!**) |
| ` PSM_SINGLE_LINE ` | Treat the image as a single text line. |
| ` PSM_SINGLE_WORD ` | Treat the image as a single word. |
| ` PSM_CIRCLE_WORD ` | Treat the image as a single word in a circle. |
| ` PSM_SINGLE_CHAR ` | Treat the image as a single character. |
| ` PSM_COUNT ` | Number of enum entries. |

## Possible return outputs ##
### Standard output channel ###

None

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
```