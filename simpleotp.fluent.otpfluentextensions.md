# OtpFluentExtensions

Namespace: SimpleOTP.Fluent

Provides fluent API for configuring [Otp](simpleotp.otp) objects.

```csharp
public static class OtpFluentExtensions
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [OtpFluentExtensions](simpleotp.fluent.otpfluentextensions)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [ExtensionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.extensionattribute)

## Methods

### **WithNewSecret(Otp, Int32)**

Creates a new [Otp](simpleotp.otp) object from the provided [OtpConfig](simpleotp.otpconfig)

```csharp
public static Otp WithNewSecret(Otp generator, int bytesLength)
```

#### Parameters

`generator` [Otp](simpleotp.otp)<br>
The [Otp](simpleotp.otp) object to configure.

`bytesLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The length of the secret in bytes.

#### Returns

[Otp](simpleotp.otp)<br>
The configured [Otp](simpleotp.otp) object.

### **WithSecret(Otp, OtpSecret)**

Creates a new [Otp](simpleotp.otp) object from the provided [OtpSecret](simpleotp.otpsecret)

```csharp
public static Otp WithSecret(Otp generator, OtpSecret secret)
```

#### Parameters

`generator` [Otp](simpleotp.otp)<br>
The [Otp](simpleotp.otp) object to configure.

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The [OtpSecret](simpleotp.otpsecret) to use.

#### Returns

[Otp](simpleotp.otp)<br>
The configured [Otp](simpleotp.otp) object.

### **WithDigits(Otp, Int32)**

Sets the [Otp.Digits](simpleotp.otp#digits) property.

```csharp
public static Otp WithDigits(Otp generator, int digits)
```

#### Parameters

`generator` [Otp](simpleotp.otp)<br>
The [Otp](simpleotp.otp) object to configure.

`digits` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of digits to use in OTP codes.

#### Returns

[Otp](simpleotp.otp)<br>
The configured [Otp](simpleotp.otp) object.

### **WithAlgorithm(Otp, OtpAlgorithm)**

Sets the [Otp.Algorithm](simpleotp.otp#algorithm) property.

```csharp
public static Otp WithAlgorithm(Otp generator, OtpAlgorithm algorithm)
```

#### Parameters

`generator` [Otp](simpleotp.otp)<br>
The [Otp](simpleotp.otp) object to configure.

`algorithm` [OtpAlgorithm](simpleotp.otpalgorithm)<br>
The algorithm to use.

#### Returns

[Otp](simpleotp.otp)<br>
The configured [Otp](simpleotp.otp) object.
