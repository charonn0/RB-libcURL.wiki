# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).cURLCloseCallback

## Method Signature
```vbnet
 Private Delegate Function cURLCloseCallback(UserData As Integer, cURLSocket As Integer) As Integer
```

## Remarks
Used in [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) to set callback functions.

## Implemented by
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[CloseCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.CloseCallback)

## See also
[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption)