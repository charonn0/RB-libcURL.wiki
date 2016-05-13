#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).Flush

##Method Signatures
```vbnet
 Function Flush(CookieFile As FolderItem = Nil) As Boolean
```
##Parameters
|Name|Type|Comment|
|----|----|-------|
|CookieFile|FolderItem|Optional. If specified, the file to save cookies to.|

##Return value
Returns `True` on success.

##Remarks
Flushes all cookies to `CookieFile`. If no `CookieFile` is specified then the [CookieJar](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.CookieJar) is used.

##Minimum version
This method is not available to versions of libcURL prior to 7.17.1.