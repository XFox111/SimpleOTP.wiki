Namespace: `SimpleOTP`

Assembly: `SimpleOTP.dll`

Initializes a new instance of the `OTPFactory` class.
```csharp
public OTPFactory(OTPConfiguration configuration, int timerUpdateInterval = 1000);
```
### Parameters
`configuration` [OTPConfiguration]()

OTP configuration for codes producing.

`timeUpdateInterval` `Int32`

Interval for timer updates in milliseconds.<br/>
Default: 1000 milliseconds (1 second)

### Returns
[OTPFactory](https://github.com/XFox111/SimpleOTP/wiki/OTPFactory).