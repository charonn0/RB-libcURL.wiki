#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).AddElement

##Method Signatures
```vbnet
 Function AddElement(Name As String, Value As String) As Boolean
 Function AddElement(Name As String, Value As FolderItem, ContentType As String = "") As Boolean
```

##Parameters
###`AddElement(String, String)`
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name of the form element (i.e. the `name` attribute of the HTML `<input>` tag)|
|Value|String|The content of the element|

###`AddElement(String, FolderItem, String)`
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name of the form element (i.e. the `name` attribute of the HTML `<input>` tag)|
|Value|FolderItem|A file to encode in the form|
|ContentType|String|Optional. The Content-Type of the file (e.g. `text/html`.)|

##Return value
Returns `True` if the operation succeeded. Check `MultipartForm.LastError` for the error number if this method returns `False`.

##Remarks
Pass a string to set a string element or a folderitem to set a file upload element.

##See also
* [`curl_formadd` function in libcURL documentation](http://curl.haxx.se/libcurl/c/curl_formadd.html)