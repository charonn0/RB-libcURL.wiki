#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Form](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form).FormAdd

##Method Signatures
    Protected Function FormAdd(Name As String, Value As FolderItem) As Boolean
    Protected Function FormAdd(Name As String, Value As String) As Boolean

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name of the form element (i.e. the `name` attribute of the HTML `<input>` tag)|
|Value|Variant|A string or folderitem|

##Return value
Returns `True` if the operation succeeded. Check `Form.LastError` for the error number if this method returns `False`.

##Notes
Calls [`libcURL.curl_form_add`](http://curl.haxx.se/libcurl/c/curl_formadd.html).

##See also
* [`Form.AddElement`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form/FormAdd)