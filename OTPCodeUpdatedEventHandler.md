Namespace: `SimpleOTP`

Assembly: `SimpleOTP.dll`

Represents method that will be called when new OTP code is generated.
```csharp
public delegate void OTPCodeUpdatedEventHandler(OTPCode code);
```
### Parameters
`code` [OTPCode](https://github.com/XFox111/SimpleOTP/wiki/OTPCode)

New OTP code instance.

### Remarks
For implementation examples please refer to [OTPFactory](https://github.com/XFox111/SimpleOTP/wiki/OTPFactory)