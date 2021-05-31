Namespace: `SimpleOTP.Models`

Assembly: `SimpleOTP.dll`

## Overloads
| Overload | Description |
| --- | --- |
| [OTPCode()](#OTPCode) | Initializes a new instance of the `OTPCode` class. |
| [OTPCode(int)](#OTPCodeint) | Initializes a new instance of the `OTPCode` class. |

## OTPCode()
Initializes a new instance of the `OTPCode` class.
```csharp
public OTPCode();
```
### Returns
[OTPCode](https://github.com/XFox111/SimpleOTP/wiki/OTPCode).

---

## OTPCode(int)
Initializes a new instance of the `OTPCode` class.
```csharp
public OTPCode(int code);
```
### Parameters
`code` `Int32`

OTP code.

### Returns
[OTPCode](https://github.com/XFox111/SimpleOTP/wiki/OTPCode).
### Remarks
Use this constructor only for HOTP key. Otherwise, fill out all properties.