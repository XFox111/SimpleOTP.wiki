# OtpConfigFluentExtensions

Namespace: SimpleOTP.Fluent

Provides fluent API for configuring [OtpConfig](simpleotp.otpconfig) objects.

```csharp
public static class OtpConfigFluentExtensions
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [OtpConfigFluentExtensions](simpleotp.fluent.otpconfigfluentextensions)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [ExtensionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.extensionattribute)

## Methods

### **WithLabel(OtpConfig, String)**

Sets the [OtpConfig.Label](simpleotp.otpconfig#label) property.

```csharp
public static OtpConfig WithLabel(OtpConfig config, string label)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
The [OtpConfig](simpleotp.otpconfig) object to configure.

`label` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The label of the OTP config.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
The configured [OtpConfig](simpleotp.otpconfig) object.

### **WithIssuer(OtpConfig, String)**

Sets the [OtpConfig.Issuer](simpleotp.otpconfig#issuer) property.

```csharp
public static OtpConfig WithIssuer(OtpConfig config, string issuer)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
The [OtpConfig](simpleotp.otpconfig) object to configure.

`issuer` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The issuer of the OTP config.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
The configured [OtpConfig](simpleotp.otpconfig) object.

### **WithAppleIssuer(OtpConfig, String, String)**

Sets the issuer info, according to Apple specification.

```csharp
public static OtpConfig WithAppleIssuer(OtpConfig config, string displayName, string domain)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
The [OtpConfig](simpleotp.otpconfig) object to configure.

`displayName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The display name of the issuer.

`domain` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The domain name of the issuer.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>

### **WithNewSecret(OtpConfig, Int32)**

Sets the [OtpConfig.Secret](simpleotp.otpconfig#secret) property with a new secret.

```csharp
public static OtpConfig WithNewSecret(OtpConfig config, int bytesLength)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
The [OtpConfig](simpleotp.otpconfig) object to configure.

`bytesLength` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The length of the secret in bytes.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
The configured [OtpConfig](simpleotp.otpconfig) object.

### **WithSecret(OtpConfig, OtpSecret)**

Sets the [OtpConfig.Secret](simpleotp.otpconfig#secret) property with specified secret.

```csharp
public static OtpConfig WithSecret(OtpConfig config, OtpSecret secret)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
The [OtpConfig](simpleotp.otpconfig) object to configure.

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret to use.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
The configured [OtpConfig](simpleotp.otpconfig) object.

### **WithAlgorithm(OtpConfig, OtpAlgorithm)**

Sets the [OtpConfig.Algorithm](simpleotp.otpconfig#algorithm) property.

```csharp
public static OtpConfig WithAlgorithm(OtpConfig config, OtpAlgorithm algorithm)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
The [OtpConfig](simpleotp.otpconfig) object to configure.

`algorithm` [OtpAlgorithm](simpleotp.otpalgorithm)<br>
The algorithm to use.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
The configured [OtpConfig](simpleotp.otpconfig) object.

**Remarks:**

Not recommended for use, since most implementations do not support custom values.

### **WithDigits(OtpConfig, Int32)**

Sets the [OtpConfig.Digits](simpleotp.otpconfig#digits) property.

```csharp
public static OtpConfig WithDigits(OtpConfig config, int digits)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
The [OtpConfig](simpleotp.otpconfig) object to configure.

`digits` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of digits to use.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
The configured [OtpConfig](simpleotp.otpconfig) object.

**Remarks:**

Not recommended for use, since most implementations do not support custom values.

### **AddCustomProperty(OtpConfig, String, String)**

Adds a custom vendor-specific property to the [OtpConfig](simpleotp.otpconfig).

```csharp
public static OtpConfig AddCustomProperty(OtpConfig config, string key, string value)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
The [OtpConfig](simpleotp.otpconfig) object to configure.

`key` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The key of the property.

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The value of the property.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
The configured [OtpConfig](simpleotp.otpconfig) object.

**Remarks:**

If set, reserved keys
 `issuer, digits, counter, secret, period and algorithm`
 will be removed from the [OtpConfig.CustomProperties](simpleotp.otpconfig#customproperties) upon it's serialization to URI.

### **CreateGenerator(OtpConfig)**

Creates a new [Otp](simpleotp.otp) object from the provided [OtpConfig](simpleotp.otpconfig)

```csharp
public static Otp CreateGenerator(OtpConfig config)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
The [OtpConfig](simpleotp.otpconfig) object to use.

#### Returns

[Otp](simpleotp.otp)<br>
A new [Otp](simpleotp.otp) object.
