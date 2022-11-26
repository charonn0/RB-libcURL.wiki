# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MIMEMessagePart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart).Stream
## Property Declaration
```realbasic
 Dim Stream As Readable
```

## Remarks
Holds a reference to the `Readable` object from which the message part contents will be read when the message is actually posted to a server. If the part [Type](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Type) is not `MIMEPartType.Callback` then this will be `Nil`.
