#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Form](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form).AddElement

##Method Signature
    Function AddElement(Name As String, Value As Variant) As Boolean

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Name|String|The name of the form element (i.e. the `name` attribute of the HTML `<input>` tag)|
|Value|Variant|A string or folderitem|

##Return value
Returns `True` if the operation succeeded. Check `Form.LastError` for the error number if this method returns `False`.

##Notes
Calls [`Form.FormAdd`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.FormAdd). Pass a string to set a string element or a folderitem to set a file upload element.

##See also
* [`Form.FormAdd`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form/FormAdd)
* [`curl_formadd` function in libcURL documentation](http://curl.haxx.se/libcurl/c/curl_formadd.html)