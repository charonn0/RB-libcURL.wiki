# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).MultipartForm

## Class Declaration
```realbasic 
 Protected Class MultipartForm
 Inherits libcURL.cURLHandle
```

## Remarks
This class represents an HTTP form that will be encoded using the [`multipart/form-data`](https://datatracker.ietf.org/doc/html/rfc7578) format.
Form elements are stored as a (read only) list of [form elements](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement). 

Use the [AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.AddElement) method to add an element to the form. Form elements contents may be either a String, a MemoryBlock, a FolderItem, an array of FolderItems, or an object which implements the `Readable` interface.

Once the MultipartForm is constructed you can pass it to the [EasyHandle.SetFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetFormData) method, or to the [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) method using `libcURL.Opts.HTTPPOST` as the option number. 

e.g.

```realbasic
Dim frm As New libcURL.MultipartForm
Call frm.AddElement("username", "Bob")
Call frm.AddElement("fileupload", SpecialFolder.Desktop.Child("foo.bin"))
Dim curl As New libcURL.EasyHandle
Call curl.SetOption(libcURL.Opts.HTTPPOST, frm)
Call curl.Perform("http://www.example.com/submit.php", 5)
```
You may also [convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Operator_Convert) a Dictionary into a new MultipartForm. If you pass a Dictionary to a method that expects a MultipartForm (for example, [cURLClient.Post](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLClient.Post)), then the Dictionary will be converted automatically.

## Event Definitions
* [SerializePart](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.SerializePart)

## Methods
* [AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.AddElement)
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Constructor)
* [Count](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Count)
* [Destructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Destructor)
* [FormAdd](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.FormAdd)
* [FormAddPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.FormAddPtr)
* [GetElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.GetElement)
* [Handle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Handle)
* [LastError](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLHandle.LastError)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Operator_Convert)
* [Serialize](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Serialize)

## Shared methods
* [Deserialize](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Deserialize)