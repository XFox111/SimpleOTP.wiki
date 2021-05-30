Namespace: `SimpleOTP.Enums`

Assembly: `SimpleOTP.dll`

OTP algorithm types.
```csharp
public enum OTPType
```

## Fields
| Field | Value | Description                                                                            |
| ----- | ----- | -------------------------------------------------------------------------------------- |
| TOTP  | 0     | Time-based One-Time Password [RFC 6238](https://datatracker.ietf.org/doc/html/rfc6238) |
| HOTP  | 1     | HMAC-based One-Time Password [RFC 4226](https://datatracker.ietf.org/doc/html/rfc4226) |