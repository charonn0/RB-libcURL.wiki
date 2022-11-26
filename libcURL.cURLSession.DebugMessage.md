# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).DebugMessage

## Event Signature
```realbasic
 Event Sub DebugMessage(MessageType As libcURL.curl_infotype, Data As String)
```

|Name|Type|Comment|
|----|----|-------|
|MessageType|`curl_infotype`|A member of the [curl_infotype](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_infotype) enum.|
|Data|String|The debug message.|

## Remarks
This event is raised only if [EasyHandle.Verbose](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.Verbose) is `True`.

## See also
* [EasyHandle.DebugMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.DebugMessage)
* [cURLClient.EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession.EasyHandle)
