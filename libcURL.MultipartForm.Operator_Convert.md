#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).Operator_Convert

##Method Signature
```vbnet
 Sub Operator_Convert(FromDict As Dictionary)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|FromDict|[`Dictionary`](http://docs.xojo.com/index.php/Dictionary)|An HTML form.|

##Notes
This method [overloads the conversion operator](http://docs.xojo.com/index.php/Operator_Convert)(`=`), permitting implicit and explicit conversion from a `Dictionary` into a `MultipartForm`. The dictionary contains `NAME`:`VALUE` pairs comprising HTML form elements: `NAME` is a string containing the form-element name; `VALUE` may be a string or a FolderItem.

##Example syntax
```vbnet
 Dim Form As New Dictionary
 Form.Value("Hello") = "world!"
 Form.Value("File") = SomeFolderItem
 Dim curlform As libcURL.MultipartForm = Form ' convert
```
```vbnet
' Using a paramarray of Pairs to construct a Dictionary which is then converted into a MultipartForm
Dim m As libcURL.MultipartForm = New Dictionary("name":"Bob", "upload":SpecialFolder.Desktop.Child("foo.bin"))
```
