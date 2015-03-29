## Description ##
Returns the loaded languages.
Includes all languages loaded by the last Init, including those loaded as dependencies of other loaded languages.

## Synopsis ##

```
getloadedlanguagesasvector
```

## Parameters ##
None

## Possible return output ##
### Standard output channel ###
Loaded languages one per line.

### Standard error channel ###
```
ErrorNotInitialized
ErrorTesseractCallFailed
```