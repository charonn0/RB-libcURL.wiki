#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLClient](https://github.com/charonn0/RB-libcURL/wiki/cURLClient).DebugMessage

##Event Signature
```vbnet
 Event Sub DebugMessage(MessageType As libcURL.curl_infotype, data As String)
```

|Name|Type|Comment|
|----|----|-------|
|MessageType|`curl_infotype`|A member of the [curl_infotype](https://github.com/charonn0/RB-libcURL/wiki/libcURL.curl_infotype) enum.|

##Notes
This event is raised only while running in the debugger.

##See also
* [libcURL.Get](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Get)
* [libcURL.Post](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Post)
* [libcURL.Put](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Put)