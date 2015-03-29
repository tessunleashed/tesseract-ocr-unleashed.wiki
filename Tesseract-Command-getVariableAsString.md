## Description ##

Trys to get the value of the variable specified in varname.
If the call fails, throws ErrorTesseractCallFailed.

## Synopsis ##

```
getvariableasstring [varname]
```

## Parameters ##
### varname ###
Name of the variable you would like to have the value of.

## Possible return outputs ##
### Standard output channel ###
One line containing the value of the variable.

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
ErrorTesseractCallFailed
```