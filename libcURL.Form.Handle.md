#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Form](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form).Handle

##Method Signature
```vbnet
 Function Handle() As Ptr
```

##Return value
Returns a pointer to the first element in the form. 

##Notes
Pass this pointer to libcURL with Option number `libcURL.Opts.HTTPPOST` to assign the form to a curl instance. 

Note that the `cURLItem.SetOption` method accepts instances of `libcURL.Form` as values directly.

##See also
* [`cURLItem.SetOption`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption)
