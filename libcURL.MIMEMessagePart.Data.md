# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MIMEMessagePart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart).Data
## Property Declaration
```realbasic
 Dim Data As String
```

## Remarks
If the message part's [Type](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Type) is `MIMEMessageType.Data`, then this property will return a copy of the message part's contents. If the `Type` is `MIMEMessageType.File` then this property returns the path to the file being used. Otherwise, this property returns an empty string.