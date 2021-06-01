Namespace: `SimpleOTP.Models`

Assembly: `SimpleOTP.dll`

OTP code object model.
```csharp
public record OTPCode
```

## Constructors
| Constructor | Description |
| --- | --- |
| [OTPCode()](https://github.com/XFox111/SimpleOTP/wiki/OTPCode.OTPCode) | Initializes a new instance of the `OTPCode` class. |
| [OTPCode(int)](https://github.com/XFox111/SimpleOTP/wiki/OTPCode.OTPCode#OTPCodeint) | Initializes a new instance of the `OTPCode` class. |

## Properties
| Property | Type | Accessor | Description |
| --- | --- | --- | --- |
| `Code` | `Int32` | get/set | Gets or sets OTP code. |
| `Expiring` | [DateTime?](https://docs.microsoft.com/en-us/dotnet/api/system.datetime?view=net-5.0) | get/set | Gets or sets date-time until the code is valid. |

## Methods
| Method | Description |
| --- | --- |
| [GetCode(string)](https://github.com/XFox111/SimpleOTP/wiki/OTPCode.GetCode) | Gets valid 6 digit or more OTP code. |