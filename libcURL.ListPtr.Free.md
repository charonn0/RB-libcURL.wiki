# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Free ([Deprecated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Destructor))

## Method Signature
```vbnet
 Sub Free()
```

## Remarks
This method has been deprecated in favor of [ListPtr.Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Destructor)

Frees the list without destroying the object. Once the list has been freed it can no longer be used. To begin a new list, call the [Append](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Append) method. This method is called automatically by the [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Destructor).

You MUST NOT free a list while it is still in use by any [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle). A list is considered "in use" once it is passed to [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) with any option number. It will remain "in use" until the same option number(s) for the same EasyHandle(s) is set to `Nil` or another `ListPtr`.