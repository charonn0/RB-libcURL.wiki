#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).Operator_Convert

##Method Signature
```vbnet
 Sub Operator_Convert(From() As String)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|From|String array|An ordered array of strings|

##Notes
Converts the passed string array into a `ListPtr`. 

```vbnet
 Dim lst As libcURL.ListPtr = Split("PWD;CWD Foo;DELE bar.bat", ";")' convert
```