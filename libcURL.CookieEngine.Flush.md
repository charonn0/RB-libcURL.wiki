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
Flushes all cookies to a file. If no file is specified then the cookiejar is used.