# Totp

Namespace: SimpleOTP

Represents a Time-based One-Time Password (TOTP) generator.

```csharp
public class Totp : Otp
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Otp](simpleotp.otp) → [Totp](simpleotp.totp)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **Period**

Gets or sets the time period (in seconds) for which each generated OTP is valid.

```csharp
public int Period { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

**Remarks:**

Also used to calculate the current counter value.

### **Secret**

Gets or sets the secret key used for generating OTPs.

```csharp
public OtpSecret Secret { get; set; }
```

#### Property Value

[OtpSecret](simpleotp.otpsecret)<br>

### **Algorithm**

Gets or sets the algorithm used for generating OTP codes.

```csharp
public OtpAlgorithm Algorithm { get; set; }
```

#### Property Value

[OtpAlgorithm](simpleotp.otpalgorithm)<br>

### **Digits**

Gets or sets the number of digits in the OTP code.

```csharp
public int Digits { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Default: 6. Recommended: 6-8.

## Constructors

### **Totp(OtpSecret)**

Initializes a new instance of the [Totp](simpleotp.totp) class with the specified secret key.

```csharp
public Totp(OtpSecret secret)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

### **Totp(OtpSecret, Int32)**

Initializes a new instance of the [Totp](simpleotp.totp) class with the specified secret key and number of OTP code digits.

```csharp
public Totp(OtpSecret secret, int period)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`period` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The time period (in seconds) for which each generated OTP is valid.

### **Totp(OtpSecret, Int32, Int32)**

Initializes a new instance of the [Totp](simpleotp.totp) class with the specified secret key, number of OTP code digits, and time period.

```csharp
public Totp(OtpSecret secret, int period, int digits)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`period` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The time period (in seconds) for which each generated OTP is valid.

`digits` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of digits in the OTP code.

### **Totp(OtpSecret, Int32, OtpAlgorithm)**

Initializes a new instance of the [Totp](simpleotp.totp) class with the specified secret key, hash algorithm, and time period.

```csharp
public Totp(OtpSecret secret, int period, OtpAlgorithm algorithm)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`period` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The time period (in seconds) for which each generated OTP is valid.

`algorithm` [OtpAlgorithm](simpleotp.otpalgorithm)<br>
The algorithm used for generating OTP codes.

### **Totp(OtpSecret, Int32, OtpAlgorithm, Int32)**

Initializes a new instance of the [Totp](simpleotp.totp) class with the specified secret key, hash algorithm, number of digits, and time period.

```csharp
public Totp(OtpSecret secret, int period, OtpAlgorithm algorithm, int digits)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`period` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The time period (in seconds) for which each generated OTP is valid.

`algorithm` [OtpAlgorithm](simpleotp.otpalgorithm)<br>
The algorithm used for generating OTP codes.

`digits` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of digits in the OTP code.

## Methods

### **Generate(Int64)**

Generates an OTP based on the specified counter value.

```csharp
public OtpCode Generate(long counter)
```

#### Parameters

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The counter value to use for OTP generation.

#### Returns

[OtpCode](simpleotp.otpcode)<br>
An instance of [OtpCode](simpleotp.otpcode) representing the generated OTP.

### **Generate(DateTimeOffset)**

Generates an OTP based on the specified date and time.

```csharp
public OtpCode Generate(DateTimeOffset date)
```

#### Parameters

`date` [DateTimeOffset](https://docs.microsoft.com/en-us/dotnet/api/system.datetimeoffset)<br>
The date and time to use for OTP generation.

#### Returns

[OtpCode](simpleotp.otpcode)<br>
An instance of [OtpCode](simpleotp.otpcode) representing the generated OTP.

### **GetCounter()**

Gets the current counter value based on the current UTC time and the configured time period.

```csharp
protected long GetCounter()
```

#### Returns

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The current counter value.
