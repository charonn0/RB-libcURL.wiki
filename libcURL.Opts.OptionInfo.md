# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Opts](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts).OptionInfo

## Class Declaration
```vbnet
 Protected Class OptionInfo
```

## Remarks
This class represents libcURL option number. Currently, only `EasyHandle` option numbers are supported.

This class cannot be instantiated using the `New` keyword. You must assign name, alias, or number to a reference to create a new instance:

```vbnet
  Dim opt As libcURL.Opts.OptionInfo = "COPYPOSTFIELDS"
```

You may pass an instance of this class directly to `EasyHandle.SetOption` as the `OptionNumber` parameter.

## Methods
* [IsSet](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.IsSet)
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.Operator_Convert)
* [StringValue](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.StringValue)
* [Value](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.Value)

## Properties
* [BindingAlias](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.BindingAlias)
* [DefaultValue](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.DefaultValue)
* [DocumentationURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.DocumentationURL)
* [IsDeprecated](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.IsDeprecated)
* [LibraryAlias](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.LibraryAlias)
* [Name](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.Name)
* [OptionNumber](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionNumber)
* [Type](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.Type)

## See also
* [OptionIterator](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Opts.OptionIterator) class
