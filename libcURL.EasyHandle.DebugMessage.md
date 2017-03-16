# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).DebugMessage

## Event Signature
```vbnet
 Event Sub DebugMessage(MessageType As curl_infotype, Data As String)
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|MessageType|`curl_infotype`|A member of the [curl_infotype](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_infotype) enum.|
|Data|String|The debug message.|

## Remarks
This event handles the [CURLOPT_DEBUGFUNCTION](http://curl.haxx.se/libcurl/c/CURLOPT_DEBUGFUNCTION.html) callback. 

This event means that the libcURL debug message contained in `Data`, being of type [`MessageType`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_infotype), has been emitted. This event is only raised if you set [`Verbose`](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Verbose)`= True`, which is `False` by default unless running in the debugger.

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[Verbose](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Verbose)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[curlDebug](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.curlDebug)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[DebugCallback](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DebugCallback)
* [libcURL.curl_infotype](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_infotype)