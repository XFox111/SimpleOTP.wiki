# OtpConfigBuilder

Namespace: SimpleOTP.Fluent

Class used to streamline OTP code configuration on client devices.

```csharp
public static class OtpConfigBuilder
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [OtpConfigBuilder](simpleotp.fluent.otpconfigbuilder)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Methods

### **UseTotp(String, Int32)**

Use TOTP configuration with optional counter period.

```csharp
public static OtpConfig UseTotp(string accountName, int period)
```

#### Parameters

`accountName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Account name.

`period` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Period in seconds.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
[OtpConfig](simpleotp.otpconfig) instance.

### **UseHotp(String, Int64)**

Use HOTP configuration with optional counter.

```csharp
public static OtpConfig UseHotp(string accountName, long counter)
```

#### Parameters

`accountName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Account name.

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
Counter value.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
[OtpConfig](simpleotp.otpconfig) instance.

### **UseApple(String, String, String)**

Use TOTP which satisfies Apple's specification requirements.

```csharp
public static OtpConfig UseApple(string accountName, string issuerName, string issuerDomain)
```

#### Parameters

`accountName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Account name.

`issuerName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Issuer/application/service display name.

`issuerDomain` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
Issuer/application/service domain name.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
[OtpConfig](simpleotp.otpconfig) instance.
