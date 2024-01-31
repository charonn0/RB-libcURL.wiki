# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Info](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info).InfoTypeIterator

## Class Declaration
```realbasic
 Protected Class InfoTypeIterator
```

## Remarks
This class iterates over a list of all known types of [InfoType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType).


## Methods
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoTypeIterator.Constructor)
* [Count](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoTypeIterator.Count)
* [MoveNext](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoTypeIterator.MoveNext)

## Properties
* [CurrentIndex As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoTypeIterator.CurrentIndex)
* [CurrentInfoType As InfoType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoTypeIterator.CurrentInfoType)

## Example
This example performs a request and then collects all the available metadata into a Dictionary:

```realbasic
  Dim curl As New cURLClient
  If curl.Get("https://www.example.com/") Then
    Dim iter As New libcURL.Info.InfoTypeIterator
    Dim info As New Dictionary
    Do
      Dim name As String = iter.CurrentInfoType.Name
      Dim value As Variant = curl.GetInfo(iter.CurrentInfoType)
      info.Value(name) = value
    Loop Until Not iter.MoveNext()
  End If
```