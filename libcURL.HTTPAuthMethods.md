# [libcURL](https://github.com/charonn0/RB-libcURL/wiki/libcURL).HTTPAuthMethods

## Class Declaration
```realbasic
 Protected Class HTTPAuthMethods
```

## Remarks
This class represents a bitmask of available or permitted HTTP and proxy authentication methods. Enabling or disabling an authentication method sets or clears the corresponding bit in the value returned from the Mask method.

This class cannot be instantiated using the `New` keyword. You must assign an integer or [CURLAUTH](https://github.com/charonn0/RB-libcURL/wiki/libcURL.CURLAUTH) value to a reference to create a new instance:

```realbasic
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
* [Basic As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Basic)
* [Bearer As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Bearer)
* [Digest As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Digest)
* [Digest_IE As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Digest_IE)
* [Negotiate As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.Negotiate)
* [NTLM As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.NTLM)
* [NTLM_WB As Boolean](https://github.com/charonn0/RB-libcURL/wiki/libcURL.HTTPAuthMethods.NTLM_WB)

## See also
* [EasyHandle.GetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.GetAuthMethods)
* [EasyHandle.SetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.EasyHandle.SetAuthMethods)
* [ProxyEngine.GetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.GetAuthMethods)
* [ProxyEngine.SetAuthMethods](https://github.com/charonn0/RB-libcURL/wiki/libcURL.ProxyEngine.SetAuthMethods)