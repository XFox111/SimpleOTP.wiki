# OtpUriFormat

Namespace: SimpleOTP

Bitwise flags for specifying the format of One-Time Password (OTP) URIs.

```csharp
public enum OtpUriFormat
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [Enum](https://docs.microsoft.com/en-us/dotnet/api/system.enum) → [OtpUriFormat](simpleotp.otpuriformat)<br>
Implements [IComparable](https://docs.microsoft.com/en-us/dotnet/api/system.icomparable), [ISpanFormattable](https://docs.microsoft.com/en-us/dotnet/api/system.ispanformattable), [IFormattable](https://docs.microsoft.com/en-us/dotnet/api/system.iformattable), [IConvertible](https://docs.microsoft.com/en-us/dotnet/api/system.iconvertible)

## Fields

| Name | Value | Description |
| --- | --: | --- |
| Minimal | 1 | Represents a minimal URI format - only non-default properties are included. |
| Full | 2 | Represents a full URI format - all properties are included. |
| Google | 16 | Represents a Google URI format. |
| Apple | 32 | Represents an Apple URI format. |
| IBM | 64 | Represents an IBM URI format. |
| Yubico | 128 | Represents a Yubico URI format. |
| IIJ | 256 | Represents an IIJ URI format. |
