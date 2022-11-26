# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartForm](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm).Handle

## Method Signature
```realbasic
 Function Handle() As Integer
```

## Return value
Returns a pointer to the first element in the form. 

## Remarks
Pass this pointer to libcURL with Option number `libcURL.Opts.HTTPPOST` to assign the form to a curl instance. 

Note that the `EasyHandle.SetOption` method accepts instances of `libcURL.MultipartForm` as values directly.

## See also
* [`EasyHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[`SetOption`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)
