## Description ##
Close down tesseract and free up all memory. End() is equivalent to destructing and reconstructing your TessBaseAPI. Once End() has been used, none of the other API functions may be used other than Init and anything declared above it in the class definition.

## Synopsis ##
```
end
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