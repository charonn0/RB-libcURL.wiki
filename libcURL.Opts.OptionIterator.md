# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts).OptionIterator

## Class Declaration
```realbasic
 Protected Class OptionIterator
```

## Remarks
This class iterates over a list of `OptionInfo` objects, either the list of all known options or the list of options that have been set for a given `EasyHandle`.


## Methods
* [Constructor](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionIterator.Constructor)
* [Count](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionIterator.Count)
* [MoveNext](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionIterator.MoveNext)

## Properties
* [CurrentIndex As Integer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionIterator.CurrentIndex)
* [CurrentOption As OptionInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionIterator.CurrentOption)

## Example
This example collects all the options that have been set for an instance of `EasyHandle` into an array of `OptionInfo` objects:

```realbasic
  Dim c As New cURLClient
  Dim iter As New libcURL.Opts.OptionIterator(c.EasyHandle)
  Dim opts() As libcURL.Opts.OptionInfo
  Do
    opts.Append(iter.CurrentOption)
  Loop Until Not iter.MoveNext()
```

## See also
* [OptionInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo) class
