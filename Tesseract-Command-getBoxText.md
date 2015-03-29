## Description ##
The recognized text is returned as a char**which is coded in the same format as a box file used in training. Constructs coordinates in the original image - not just the rectangle. page\_number is a 0-based page index that will appear in the box file.**

## Synopsis ##

```
getboxtext [page_number]
```

## Parameters ##
### page\_number ###
Number of the page you want to get.

## Possible return output ##
### Standard output channel ###
Returns the complete recognized text as box text, so possibly a larger amount of lines.

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
```