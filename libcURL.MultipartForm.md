# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).MultipartForm

## Class Declaration
```vbnet 
 Protected Class MultipartForm
 Inherits libcURL.cURLHandle
```

## Remarks
This class represents a linked list of [form elements](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement) that is managed by libcURL.
Use the [AddElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.AddElement) method to add an element to the form. Form elements contents may be either a string, a Ptr to a memory buffer, a FolderItem, or an object which implements the `Readable` interface.

Once the MultipartForm is constructed you can pass it to the [EasyHandle.SetFormData](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetFormData) method, or to the [EasyHandle.SetOption](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOption) method using `libcURL.Opts.HTTPPOST` as the option number. Form elements may also contain nested forms, but you must use the [FormAdd](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.FormAdd) method to construct them.

e.g.

```vbnet
Dim frm As New libcURL.MultipartForm
Call frm.AddElement("username", "Bob")
Call frm.AddElement("fileupload", SpecialFolder.Desktop.Child("foo.bin"))
Dim curl As New libcURL.EasyHandle
Call curl.SetOption(libcURL.Opts.HTTPPOST, frm)
Call curl.Perform("http://www.example.com/submit.php", 5)
```
You may also [convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartForm.Operator_Convert) a Dictionary into a new MultipartForm. If you pass a Dictionary to a method that expects a MultipartForm, then the Dictionary will be converted automatically.

You **must** maintain a reference to this object for the entire duration of all associated transfers. If the object goes out of scope and is destroyed then the underlying memory allocated by libcURL will be freed; doing this while libcURL is still using it will lead to failure.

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