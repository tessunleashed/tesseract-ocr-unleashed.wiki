## Description ##

Restrict recognition to a sub-rectangle of the image. Call after [SetImage](DCTsetimage.md). Each SetRectangle clears the recogntion results so multiple rectangles can be recognized with the same image.

## Synopsis ##

```
setrectangle [left] [top] [width] [height]
```

## Parameters ##
| **Name** | **Type** | **Description** |
|:---------|:---------|:----------------|
| left | int | Left margin. |
| top | int | Top margin. |
| width | int | Rectangle width. |
| height | int | Rectangle height. |

## Possible return outputs ##
### Standard output channel ###

None

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
```