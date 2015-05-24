#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).DebugMessage

##Event Signature
```vbnet
 Event Sub DebugMessage(MessageType As libcURL.curl_infotype, data As String)
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|MessageType|`curl_infotype`|A member of the [curl_infotype](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_infotype) enum.|
|data|String|The debug message.|

##Notes
A libcURL debug message of type [MessageType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_infotype). This event is only raised if you set [`Verbose`](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Verbose)`=True`

##See also
* [cURLItem.Verbose](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.Verbose)
* [cURLItem._curlDebug](https://github.com/charonn0/RB-libcURL/wiki/cURLItem._curlDebug)
* [cURLItem.DebugCallback](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.DebugCallback)
* [libcURL.curl_infotype](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_infotype)