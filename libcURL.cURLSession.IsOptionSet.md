# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[cURLSession](https://github.com/charonn0/RB-libcURL/wiki/libcURL.cURLSession).IsOptionSet

## Method Signature
```realbasic
 Function IsOptionSet(OptionNumber As Integer) As Boolean
```

## Parameters
|Name|Type|Comment|
|----|----|-------|
|OptionNumber|Integer|The libcURL option value to look up.|

## Return value
Returns `True` if the option has been modified from it's default value.

## Remarks
This method returns True if the OptionNumber has already been set on the EasyHandle. This method doesn't know about options that were set using the [SetOptionPtr](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetOptionPtr) method.

## See also
* [libcURL.Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts) module containing option number constants
* [OptionInfo](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo) class
* [OptionIterator](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionIterator) class
