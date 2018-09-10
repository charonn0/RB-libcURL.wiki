# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[URL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.URL).Constructor

## Method Signatures
```vbnet
 Sub Constructor(InitialURL As String = "", GlobalInitFlags As Integer = libcURL.CURL_GLOBAL_DEFAULT)
 Sub Constructor(CopyURL As libcURL.URL)
```

## Parameters
#### `Constructor(String, Integer)`

|Name|Type|Comment|
|----|----|-------|
|InitialURL|`String`|Optional. A URL to be parsed.|
|GlobalInitFlags|Integer|Optional. A `CURL_GLOBAL_*` constant with which to initialize libcURL.|

#### `Constructor(URL)`

|Name|Type|Comment|
|----|----|-------|
|CopyURL|`URL`|An existing `URL` to be duplicated.|

## Remarks
Constructs a URL parser, optionally initializing it to the InitialURL parameter or copying an existing `URL`.

## Availability
This feature was added in libcURL 7.62.0