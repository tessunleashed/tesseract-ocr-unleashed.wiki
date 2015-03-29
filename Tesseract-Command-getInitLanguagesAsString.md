## Description ##

Returns the languages string used in the last valid initialization.
If the last initialization specified "deu+hin" then that will be returned. If hin loaded eng automatically as well, then that will not be included in this list. To find the languages actually loaded use [GetLoadedLanguagesAsVector](Tesseract Command getLoadedLanguagesAsVector).

## Synopsis ##

```
getinitlanguagesasstring
```

## Parameters ##
None

## Possible return output ##
### Standard output channel ###
Language string used in the last valid initialization.

### Standard error channel ###
```
ErrorNotInitialized
```