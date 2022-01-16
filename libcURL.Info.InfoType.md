# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).[Info](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info).InfoType

## Class Declaration
```xojo
 Protected Class InfoType
```

## Remarks
This class represents a libcURL infotype number.

This class cannot be instantiated using the `New` keyword. You must assign a name, alias, or number to a reference to create a new instance:

```xojo
  Dim info As libcURL.Info.InfoType = "EFFECTIVE_METHOD"
```

You may pass an instance of this class directly to `EasyHandle.GetInfo` as the `InfoType` parameter.

## Methods
* [Operator_Compare](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.Operator_Compare)
* [Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.Operator_Convert)
* [StringValue](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.StringValue)
* [Value](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.Value)

## Properties
* [BindingAlias As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.BindingAlias)
* [DefaultValue As Variant](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.DefaultValue)
* [DocumentationURL As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.DocumentationURL)
* [IsAvailable As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.IsAvailable)
* [IsDeprecated As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.IsDeprecated)
* [LibraryAlias As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.LibraryAlias)
* [MinimumVersion As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.MinimumVersion)
* [Name As String](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.Name)
* [Number As Int32](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.Number)
* [Replacement As InfoType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.Replacement)
* [Type As OptionType](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoType.Type)

## See also
* [InfoTypeIterator](https://github.com/charonn0/RB-libcURL/wiki/libcURL.Info.InfoTypeIterator) class
