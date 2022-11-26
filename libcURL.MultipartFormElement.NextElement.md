# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[MultipartFormElement](https://github.com/charonn0/RB-libcURL/wiki/libcURL.MultipartFormElement).NextElement
## Property Declaration
```realbasic
 Dim NextElement As MultipartFormElement
```

## Remarks
Form elements are stored as a linked list. This property allows you to traverse the list from first to last. The last element will have `Nil` as its `NextElement`.

## Example
This example copies all the elements in a form to an array:

```realbasic
  Dim elements() As libcURL.MultipartFormElement
  Dim form As libcURL.MultipartForm ' assume a valid form object
  Dim e As libcURL.MultipartFormElement = form.GetElement(0) ' get the first element
  Do Until e = Nil
    elements.Append(e)
    e = e.NextElement
  Loop
```