# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).MIMEMessage

## Class Declaration
```vbnet 
 Protected Class MIMEMessage
 Inherits libcURL.cURLHandle
```

## Remarks
**Note**: This class is only available when using libcurl 7.56.0 or later.

This class represents a linked list of [MIME parts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessagePart) that is managed by libcURL.
Use the [AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.AddElement) method to add a part to the message. Message parts contents may be either a string, a FolderItem, another `MIMEMessage`, or an object which implements the `Readable` interface.

Once the MIMEMessage is constructed you can pass it to the [EasyHandle.SetFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetFormData) method, or to the [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) method using `libcURL.Opts.MIMEPOST` as the option number. 

e.g.

```vbnet
Dim curl As New libcURL.EasyHandle
Dim frm As New libcURL.MIMEMessage(curl)
Call frm.AddElement("username", "Bob")
Call frm.AddElement("fileupload", SpecialFolder.Desktop.Child("foo.bin"))
Call curl.SetOption(libcURL.Opts.MIMEPOST, frm)
Call curl.Perform("http://www.example.com/submit.php", 5)
```

You **must** maintain a reference to this object for the entire duration of all associated transfers. If the object goes out of scope and is destroyed then the underlying memory allocated by libcURL will be freed; doing this while libcURL is still using it will lead to failure.

## Methods
* [AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.AddElement)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.Constructor)
* [Count](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.Count)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.Destructor)
* [GetElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.GetElement)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.Operator_Compare)

## Properties
* [FirstPart As MIMEMessagePart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.FirstPart)

## Enumerations
* [TransferEncoding](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MIMEMessage.TransferEncoding)