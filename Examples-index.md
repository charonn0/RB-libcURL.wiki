## EasyHandle
* Creating a new handle
* Duplicating an existing handle
* Setting options
* Getting information
* Performing a transfer

## MultiHandle
* Creating a new handle
* Adding an EasyHandle
* Performing a transfer

## ShareHandle
* Creating a new handle
* Adding an EasyHandle

## ListPtr
* Creating a new list
* Creating a list from a string array
* Adding a string to a list
* Using lists

## MultipartForm
* Creating a new form
* Creating a form from a Dictionary
* Adding a form element
* Using forms


***
## Create an EasyHandle
```vbnet
   Dim curleasy As New libcURL.EasyHandle
```
## Duplicate an EasyHandle
```vbnet
   Dim dupeasy As New libcURL.EasyHandle(srcEasyHandle)
```


## Set an option
```vbnet
   Dim curleasy As New libcURL.EasyHandle
   If Not curleasy.SetOption(OptionNumber, OptionValue)
```