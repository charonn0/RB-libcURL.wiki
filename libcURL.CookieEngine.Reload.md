# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[CookieEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine).Reload

## Method Signatures
```vbnet
 Function Reload(CookieFile As FolderItem = Nil) As Boolean
```
## Parameters
|Name|Type|Comment|
|----|----|-------|
|CooikieFile|FolderItem|Optional. The cookie file to reload.|

## Return value
Returns true if the operation succeeded; if it returns false then check EasyHandle.LastError.

## Remarks
Reloads the cookie list from the `CookieFile`. If no `CookieFile` is specified then the [CookieJar](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CookieEngine.CookieJar) is used.