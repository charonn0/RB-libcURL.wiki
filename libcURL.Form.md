# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).Form

##Class Declaration
```vbnet 
 Protected Class libcURL.Form
 Inherits libcURL.cURLHandle
 Implements ErrorHandler
```

##Notes
This class represents a linked list of form elements that are managed by libcURL.
Use the [AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.AddElement) method to add a form element to the form. Form elements may be either strings or folderitems (for uploading)

Once the form is constructed you can pass it to the [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/cURLItem).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/cURLItem.SetOption) method using `libcURL.Opts.HTTPPOST` as the option number.

e.g.

```vbnet
Dim frm As New libcURL.Form
Call frm.AddElement("username", "Bob")
Call frm.AddElement("fileupload", SpecialFolder.Desktop.Child("foo.bin"))
Dim sock As New cURLItem
Call sock.SetOption(libcURL.Opts.HTTPPOST, frm)
Call sock.Perform("http://www.example.com/submit.php", 5)
```

You **must** maintain a reference to this object for the entire duration of all associated transfers. If the object goes out of scope and is destroyed then the underlying memory allocated by libcURL will be freed; doing this while libcURL is still using it will lead to failure.

##Methods
* [AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.AddElement)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.Destructor)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.LastError)

##Class Interfaces
* [ErrorHandler](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ErrorHandler)