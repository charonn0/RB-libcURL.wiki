# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).HTTPAuthMethods

## Class Declaration
```vbnet
 Protected Class HTTPAuthMethods
```

## Remarks
This class represents a bitmask of available or permitted HTTP and proxy authentication methods. Enabling or disabling an authentication method sets or clears the corresponding bit in the value returned from the Mask method.

This class cannot be instantiated using the `New` keyword. You must assign an integer or [CURLAUTH](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CURLAUTH) value to a reference to create a new instance:

```vbnet
  Dim auth As libcURL.HTTPAuthMethods = 0
```

You may pass this class directly to EasyHandle.SetOption.

## Methods
* [Mask](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Mask)
* [Operator_Convert](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Operator_Convert)
* [SetAll](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.SetAll)
* [SetOnly](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.SetOnly)
* [SetSafe](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.SetSafe)

## Properties
* [Basic](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Basic)
* [Bearer](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Bearer)
* [Digest](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Digest)
* [Digest_IE](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Digest_IE)
* [Negotiate](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Negotiate)
* [NTLM](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.NTLM)
* [NTLM_WB](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.NTLM_WB)

## See also
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[GetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetAuthMethods)
* [EasyHandle](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle).[SetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetAuthMethods)
* [ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).[GetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.GetAuthMethods)
* [ProxyEngine](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine).[SetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.SetAuthMethods)