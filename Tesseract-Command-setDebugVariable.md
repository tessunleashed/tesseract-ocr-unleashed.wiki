## Description ##

Set the value of an internal debug parameter. Supply the name of the debug parameter and the value as a string, just as you would in a config file.
Settings will revert to defaults on End().

## Synopsis ##

```
setdebugvariable [var] [val]
```

## Parameters ##

### var ###
Debug parameter name.

### val ###
Debug parameter value.

## Possible return outputs ##
### Standard output channel ###

None

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
ErrorTesseractCallFailed
```