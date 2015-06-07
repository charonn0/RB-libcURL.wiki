#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).RemoveItem

##Method Signature
```vbnet
 Function RemoveItem(Item As EasyHandle) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be removed|

##Return value
Returns `True` if the operation succeeded. Check [ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.LastError) for the error number if this method returns `False`.

##Notes
Removes the easy handle from the share and then [calls the overridden `RemoveItem` method](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.RemoveItem).

##See also
* [ShareHandle.AddItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.AddItem)