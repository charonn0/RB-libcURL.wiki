#[libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[ListPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr).Item

##Method Signature
```vbnet
 Function Item(Index As Integer) As String
```

##Parameters
|Name|Type|Comment|
|----|----|-------|
|Index|Integer|The index of the string to get. The first item is at Index `0`|

##Return value
A copy of the string at `Index`.

##Remarks
If the list does not contain a string at `Index` (or the list is empty,) an **OutOfBoundsException** will be raised. If the next item it the list invalid, a **NilObjectException** will be raised.

###Performance considerations
Each invocation traverses the entire list up to `Index`. As such, the execution time to iterate over the entire list rises exponentially with the number of items. It is much, much faster to [convert the list into a string array](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Operator_Convert), and then use Xojo's built-in array manipulation methods to access the data.

##Syntax example
```vbnet
  Dim lst As libcURL.ListPtr = Array("Hello", "world", "!")
  For i As Integer = 0 To lst.Count - 1
    MsgBox(lst.Item(i))
  Next
```
##See also
* [ListPtr.Count](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ListPtr.Count)