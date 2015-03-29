## Description ##

Set the value of an internal parameter. Supply the name of the parameter and the value as a string, just as you would in a config file.
Settings will revert to defaults on End().

## Synopsis ##

```
setvariable [var] [val]
```

## Parameters ##

### var ###
Parameter name.

### val ###
Parameter value.

## Possible return outputs ##
### Standard output channel ###

None

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
ErrorTesseractCallFailed
```