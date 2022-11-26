# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MIMEMessagePart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart).DataSize
## Property Declaration
```realbasic
 Dim DataSize As Integer
```

## Remarks
If the message part's `Type` is `MIMEMessageType.File`, then this property will return length of the file in bytes, otherwise this property will return the length of the [Data](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Data) in bytes.
