## Description ##

Read a "config" file containing a set of param, value pairs. Searches the standard places: tessdata/configs, tessdata/tessconfigs and also accepts a relative or absolute path name.

Note: only non-init params will be set (init params are set by Init()).

## Synopsis ##

```
readconfigfile [filename]
```

## Parameters ##

### filename ###

Config file name.

## Possible return outputs ##
### Standard output channel ###

None

### Standard error channel ###
```
ErrorNotInitialized
ErrorWrongArgumentsNumber
```