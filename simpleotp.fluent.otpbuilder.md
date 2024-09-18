# OtpBuilder

Namespace: SimpleOTP.Fluent

Class used to streamline OTP code generation on client devices.

```csharp
public static class OtpBuilder
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [OtpBuilder](simpleotp.fluent.otpbuilder)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **UseTotp(Int32)**

Use TOTP generator with optional counter period.

```csharp
public static Otp UseTotp(int period)
```

#### Parameters

`period` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Period in seconds.

#### Returns

[Otp](simpleotp.otp)<br>
[Otp](simpleotp.otp) instance.

### **UseHotp(Int64)**

Use HOTP generator with optional counter value.

```csharp
public static Otp UseHotp(long counter)
```

#### Parameters

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
Counter value.

#### Returns

[Otp](simpleotp.otp)<br>
[Otp](simpleotp.otp) instance.

### **FromConfig(OtpConfig)**

Creates [Otp](simpleotp.otp) instance from [OtpConfig](simpleotp.otpconfig) object.

```csharp
public static Otp FromConfig(OtpConfig config)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
[OtpConfig](simpleotp.otpconfig) object.

#### Returns

[Otp](simpleotp.otp)<br>
[Otp](simpleotp.otp) instance.
