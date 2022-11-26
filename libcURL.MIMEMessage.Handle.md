# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MIMEMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage).Handle

## Method Signature
```realbasic
 Function Handle() As Integer
```

## Return value
Returns a pointer to the first element in the form. 

## Remarks
Pass this pointer to libcURL with Option number `libcURL.Opts.MIMEPOST` to assign the form to a curl instance. 

Note that the `EasyHandle.SetOption` method accepts instances of `libcURL.MIMEMessage` as values directly.

## See also
* [`EasyHandle`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[`SetOption`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)
