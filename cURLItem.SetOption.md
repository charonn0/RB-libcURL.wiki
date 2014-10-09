#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).SetOption

##Method Signature
```vbnet 
 Function SetOption(OptionNumber As Integer, NewValue As Variant) As Boolean
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|OptionNumber|Integer|A cURL option number|
|NewValue|Variant (see notes)|The new value for the option|

##Return value
If the option was set this method returns `True`. If it returns `False` the option was not set and the curl error number is stored in [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[LastError](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.LastError).

##Notes
`SetOption` accepts a Variant as the option value, but only the following datatypes are supported:

* Boolean
* Integer
* Ptr
* String
* MemoryBlock
* FolderItem
* [`libcURL.Form`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form)
* [`libcURL.curl_slist`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist)

`SetOption` will also accept certain delegates as new values but that is intended for internal use only. If the curl option number is documented to accept `NULL`, then you may pass `Nil`. 

Setting an option value to an unsupported type will raise a **TypeMismatchException**.

Setting an option that does not allow `NULL` to `Nil` will raise a **NilObjectException**.

##See also
* [cURLItem.Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Perform)
* [libcURL.Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts)