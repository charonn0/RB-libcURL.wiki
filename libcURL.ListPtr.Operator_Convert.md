#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Operator_Convert

##Method Signature
```vbnet
 Sub Operator_Convert(From() As String)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|From|String array|An ordered array of strings|

##Notes
This method [overloads the conversion operator](http://docs.xojo.com/index.php/Operator_Convert)(`=`), permitting implicit and explicit conversion from a string array into a `ListPtr`. 

```vbnet
 Dim lst As libcURL.ListPtr = Split("PWD;CWD Foo;DELE bar.bat", ";")' convert
```
##See also
* [cURLHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle).[Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.Operator_Convert)
* [ListPtr.Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Operator_Compare)