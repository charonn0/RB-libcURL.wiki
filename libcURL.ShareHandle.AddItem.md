#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ShareHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle).AddItem

##Method Signature
```vbnet
 Function AddItem(Item As EasyHandle) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle)|The `EasyHandle` to be added|

##Return value
Returns `True` if the operation succeeded. Check [MultiHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle).[LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.LastError) for the error number if this method returns `False`.

##Notes
Adds the `Item` to the share, and then calls the overridden [MultiHandle.AddItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.AddItem) method.

Once all items have been added, call [MultiHandle.Perform](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultiHandle.Perform) to begin the transfer(s).

##See also
* [ShareHandle.RemoveItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ShareHandle.RemoveItem)
* [`CURLOPT_SHARE`](http://curl.haxx.se/libcurl/c/CURLOPT_SHARE.html) in the libcURL documentation 