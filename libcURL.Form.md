# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).Form

##Class Declaration
    Class libcURL.Form

##Notes
This class represents a linked list of form elements that are managed by libcURL.
Use the [AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.AddElement) method to add a form element to the form. Form elements may be either strings or folderitems (for uploading)

Once the form is constructed you can pass it to the [cURLItem](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLItem).[SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLItem.SetOption) method using `libcURL.Opts.HTTPPOST` as the option number.

e.g.

     Dim frm As New libcURL.Form
     Call frm.AddElement("username", "Bob")
     Dim sock As New cURLItem
     Call sock.SetOption(libcURL.Opts.HTTPPOST, frm)
     Call sock.Perform("http://www.example.com/submit.php", 5)

##Methods
* [AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.AddElement)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.Constructor)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.Destructor)
* [FormAdd](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.FormAdd)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Form.LastError)