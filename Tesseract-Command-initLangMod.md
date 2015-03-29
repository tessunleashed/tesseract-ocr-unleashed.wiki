## Description ##

Init only the lang model component of Tesseract. The only functions that work after this init are [SetVariable](Tesseract Command setVariable) and [IsValidWord](Tesseract Command isValidWord).

## Synopsis ##

```
initLangMod [datapath] [languages]
```

## Parameters ##
### datapath ###
Path to tessdata folder containing language training files.  If it contains spaces please put in quotation marks.

### languages ###
All init languages, concatenated with "+".
Use ISO 639-3 strings (the same as your language files have).

## Possible return outputs ##
### Standard output channel ###
None
### Standard error channel ###
```
ErrorWrongArgumentsNumber
```