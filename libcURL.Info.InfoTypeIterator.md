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
This example collects all known info types into an array of `InfoType` objects:

```realbasic
  Dim iter As New libcURL.Info.InfoTypeIterator()
  Dim info() As libcURL.Info.InfoType
  Do
    info.Append(iter.CurrentInfoType)
  Loop Until Not iter.MoveNext()
```