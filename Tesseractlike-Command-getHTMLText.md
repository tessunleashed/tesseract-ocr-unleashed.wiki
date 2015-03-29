## Description ##
Calls [GetHOCRText](DCTgethocrtext.md) to make a HTML-formatted string with hOCR markup from the internal data structures and adds 

&lt;html&gt;

 and 

&lt;body&gt;

 tags. page\_number is 0-based but will appear in the output as 1-based.


## Synopsis ##

```
gethtmltext [page_number]
```

## Parameters ##
### page\_number ###
Number of the page you want to get.

## Possible return output ##
### Standard output channel ###
Returns the complete recognized text as hOCR, so possibly a larger amount of lines.

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
```