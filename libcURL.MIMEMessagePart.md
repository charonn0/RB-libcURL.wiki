# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).MIMEMessagePart

## Class Declaration
```realbasic 
 Protected Class MIMEMessagePart
```

## Remarks
This class represents a single part in a multi-part [MIMEMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage) object. It provides read-only access to all of the message part's properties.

## Methods
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Constructor)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Operator_Compare)

## Properties (Read only)
* [ContentType As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.ContentType)
* [Data As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Data)
* [DataSize As UInt32](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.DataSize)
* [FileName As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.FileName)
* [Flags As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Flags)
* [Headers As ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Headers)
* [Name As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Name)
* [NextPart As MIMEMessagePart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.NextPart)
* [Stream As Readable](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Stream)
* [SubPart As MIMEMessage](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.SubPart)
* [Type As MIMEMessageType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.Type)
* [UserHeaders As ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart.UserHeaders)