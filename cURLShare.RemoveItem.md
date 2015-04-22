#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLShare](https://github.com/charonn0/RB-libcURL/wiki/cURLShare).RemoveItem

##Method Signature
```vbnet
 Function RemoveItem(Item As cURLItem) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Item|[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem)|The `cURLItem` to be removed|

##Return value
Returns `True` if the operation succeeded. Check [cURLShare](https://github.com/charonn0/RB-libcURL/wiki/cURLShare).[LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.LastError) for the error number if this method returns `False`.

##Notes
Removes the easy handle from the share and then [calls the overridden `RemoveItem` method](https://github.com/charonn0/RB-libcURL/wiki/cURLMulti.RemoveItem).

##See also
* [cURLShare.AddItem](https://github.com/charonn0/RB-libcURL/wiki/cURLShare.AddItem)