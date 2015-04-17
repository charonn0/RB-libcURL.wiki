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
`SetOption` is the primary interface to the easy_handle. Call this method with a curl option number and a value that is acceptable for that option. `SetOption` does not check that a value is valid for a particular option (except Nil,) however it does enforce type safety of the value and will raise an exception if an unsupported type is passed.

`NewValue` may be a `Boolean`, `Integer`, `Ptr`, `String`, `MemoryBlock`, `FolderItem`, [`libcURL.Form`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form), [`libcURL.curl_slist`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_slist), or a Delegate matching [`cURLCallback`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLCallback), [`cURLCloseCallback`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLCloseCallback), [`cURLDebugCallback`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLDebugCallback), [`cURLOpenCallback`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLOpenCallback), [`cURLProgressCallback`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLProgressCallback), or [`cURLSSLInitCallback`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.cURLSSLInitCallback).

Passing a `Nil` object as `NewValue` will raise an exception unless the option explicitly accepts `NULL`.

Setting an option value to an unsupported type will raise a **TypeMismatchException**.

Setting an option that does not allow `NULL` to `Nil` will raise a **NilObjectException**.

##See also
* [cURLItem.Perform](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Perform)
* [libcURL.Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts)