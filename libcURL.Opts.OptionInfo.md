# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts).OptionInfo

## Class Declaration
```realbasic
 Protected Class OptionInfo
```

## Remarks
This class represents a libcURL option number. Currently, only `EasyHandle` option numbers are supported.

This class cannot be instantiated using the `New` keyword. You must assign a name, alias, or number to a reference to create a new instance:

```realbasic
  Dim opt As libcURL.Opts.OptionInfo = "COPYPOSTFIELDS"
```

You may pass an instance of this class directly to `EasyHandle.SetOption` as the `OptionNumber` parameter.

## Methods
* [IsSet](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.IsSet)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.Operator_Convert)
* [StringValue](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.StringValue)
* [Value](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.Value)

## Properties
* [BindingAlias As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.BindingAlias)
* [DefaultValue As Variant](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.DefaultValue)
* [DocumentationURL As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.DocumentationURL)
* [IsAvailable As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.IsAvailable)
* [IsDeprecated As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.IsDeprecated)
* [IsNullable As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.IsNullable)
* [LibraryAlias As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.LibraryAlias)
* [MinimumVersion As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.MinimumVersion)
* [Name As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.Name)
* [OptionNumber As Int32](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.OptionNumber)
* [Type As OptionType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionInfo.Type)

## See also
* [OptionIterator](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionIterator) class
