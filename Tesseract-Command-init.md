## Description ##
Start new Tesseract instance.
Has to be called before any Post-init-calls can be used.

## Synopsis ##

```
init [datapath] [languages] [ocr_engine_mode]
```


```
init [datapath] [languages]
```


```
init
```

## Parameters ##

### datapath ###
Path to tessdata folder containing language training files.  If it contains spaces please put in quotation marks.

### languages ###
All init languages, concatenated with "+".
Use ISO 639-3 strings (the same as your language files have).

### ocr\_engine\_mode ###

(optional)

The following OCR Engine Modes can be selected:

| **Mode** | **Description** |
|:---------|:----------------|
| OEM\_TESSERACT\_ONLY | Run Tesseract only - fastest |
|OEM\_CUBE\_ONLY | Run Cube only - better accuracy, but slower |
| OEM\_TESSERACT\_CUBE\_COMBINED | Run both and combine results - best accuracy |
| OEM\_DEFAULT | Used for partial init calls. |


## Possible return outputs ##
### Standard output channel ###
None

### Standard error channel ###
```
ErrorTesseractAlreadyInitialized
ErrorTesseractNotInitialized
ErrorWrongArgumentsNumber
```