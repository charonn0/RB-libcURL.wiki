#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLShare](https://github.com/charonn0/RB-libcURL/wiki/cURLShare).AddItem

##Method Signature
```vbnet
 Function AddItem(Item As cURLItem) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)|The `cURLItem` to be added|

##Return value
Returns `True` if the operation succeeded. Check [cURLMulti](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti).[LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.LastError) for the error number if this method returns `False`.

##Notes
Adds the `Item` to the share, and then calls the overridden [cURLMulti.AddItem](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.AddItem) method.

Once all items have been added, call [cURLMulti.Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.Perform) to begin the transfer(s).

##See also
* [cURLShare.RemoveItem](https://github.com/charonn0/RB-libcURL/wiki/cURLShare.RemoveItem)
* [`CURLOPT_SHARE`](http://curl.haxx.se/libcurl/c/CURLOPT_SHARE.html) in the libcURL documentation 