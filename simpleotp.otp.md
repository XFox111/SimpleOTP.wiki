# Otp

Namespace: SimpleOTP

Represents an abstract class for generating and validating One-Time Passwords (OTP).

```csharp
public abstract class Otp
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Otp](simpleotp.otp)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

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

### **Otp(OtpSecret, OtpAlgorithm, Int32)**

Initializes a new instance of the [Otp](simpleotp.otp) class.

```csharp
public Otp(OtpSecret secret, OtpAlgorithm algorithm, int digits)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`algorithm` [OtpAlgorithm](simpleotp.otpalgorithm)<br>
The algorithm used for generating OTP codes.

`digits` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of digits in the OTP code.

### **Otp(OtpSecret, OtpAlgorithm)**

Initializes a new instance of the [Otp](simpleotp.otp) class.

```csharp
public Otp(OtpSecret secret, OtpAlgorithm algorithm)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`algorithm` [OtpAlgorithm](simpleotp.otpalgorithm)<br>
The algorithm used for generating OTP codes.

### **Otp(OtpSecret, Int32)**

Initializes a new instance of the [Otp](simpleotp.otp) class.

```csharp
public Otp(OtpSecret secret, int digits)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`digits` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of digits in the OTP code.

### **Otp(OtpSecret)**

Initializes a new instance of the [Otp](simpleotp.otp) class.

```csharp
public Otp(OtpSecret secret)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

## Methods

### **Generate()**

Generates an OTP code.

```csharp
public OtpCode Generate()
```

#### Returns

[OtpCode](simpleotp.otpcode)<br>
The generated OTP code.

### **Generate(Int64)**

Generates an OTP code for the specified counter value.

```csharp
public OtpCode Generate(long counter)
```

#### Parameters

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The counter value to generate the OTP code for.

#### Returns

[OtpCode](simpleotp.otpcode)<br>
The generated OTP code.

### **Validate(OtpCode)**

Validates an OTP code.

```csharp
public bool Validate(OtpCode code)
```

#### Parameters

`code` [OtpCode](simpleotp.otpcode)<br>
The OTP code to validate.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the OTP code is valid; otherwise, `false`.

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
Implementation for the [Otp.Algorithm](simpleotp.otp#algorithm) algorithm was not found.
 Use [HashAlgorithmProviders.AddProvider(OtpAlgorithm, KeyedHashAlgorithm)](simpleotp.hashalgorithmproviders#addproviderotpalgorithm-keyedhashalgorithm) to register an implementation.

### **Validate(OtpCode, ToleranceSpan)**

Validates an OTP code with tolerance.

```csharp
public bool Validate(OtpCode code, ToleranceSpan tolerance)
```

#### Parameters

`code` [OtpCode](simpleotp.otpcode)<br>
The OTP code to validate.

`tolerance` [ToleranceSpan](simpleotp.tolerancespan)<br>
The tolerance span for code validation.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the OTP code is valid; otherwise, `false`.

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
Implementation for the [Otp.Algorithm](simpleotp.otp#algorithm) algorithm was not found.
 Use [HashAlgorithmProviders.AddProvider(OtpAlgorithm, KeyedHashAlgorithm)](simpleotp.hashalgorithmproviders#addproviderotpalgorithm-keyedhashalgorithm) to register an implementation.

### **Validate(OtpCode, ToleranceSpan, Int32&)**

Validates an OTP code with tolerance and returns the resynchronization value.

```csharp
public bool Validate(OtpCode code, ToleranceSpan tolerance, Int32& resyncValue)
```

#### Parameters

`code` [OtpCode](simpleotp.otpcode)<br>
The OTP code to validate.

`tolerance` [ToleranceSpan](simpleotp.tolerancespan)<br>
The tolerance span for code validation.

`resyncValue` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>
The resynchronization value. Indicates how much given OTP code is ahead or behind the current counter value.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the OTP code is valid; otherwise, `false`.

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
Implementation for the [Otp.Algorithm](simpleotp.otp#algorithm) algorithm was not found.
 Use [HashAlgorithmProviders.AddProvider(OtpAlgorithm, KeyedHashAlgorithm)](simpleotp.hashalgorithmproviders#addproviderotpalgorithm-keyedhashalgorithm) to register an implementation.

### **Validate(OtpCode, ToleranceSpan, Int64, Int32&)**

Validates an OTP code with tolerance and base counter value, and returns the resynchronization value.

```csharp
public bool Validate(OtpCode code, ToleranceSpan tolerance, long baseCounter, Int32& resyncValue)
```

#### Parameters

`code` [OtpCode](simpleotp.otpcode)<br>
The OTP code to validate.

`tolerance` [ToleranceSpan](simpleotp.tolerancespan)<br>
The tolerance span for code validation.

`baseCounter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The base counter value.

`resyncValue` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>
The resynchronization value. Indicates how much given OTP code is ahead or behind the current counter value.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the OTP code is valid; otherwise, `false`.

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
Implementation for the [Otp.Algorithm](simpleotp.otp#algorithm) algorithm was not found.
 Use [HashAlgorithmProviders.AddProvider(OtpAlgorithm, KeyedHashAlgorithm)](simpleotp.hashalgorithmproviders#addproviderotpalgorithm-keyedhashalgorithm) to register an implementation.

### **GetCounter()**

Gets the current counter value.

```csharp
protected abstract long GetCounter()
```

#### Returns

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The current counter value.

### **Compute(Int64)**

Computes the OTP code for the specified counter value.

```csharp
protected int Compute(long counter)
```

#### Parameters

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The counter value to compute the OTP code for.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The OTP code for the specified counter value.

#### Exceptions

[InvalidOperationException](https://docs.microsoft.com/en-us/dotnet/api/system.invalidoperationexception)<br>
Implementation for the [Otp.Algorithm](simpleotp.otp#algorithm) algorithm was not found.
 Use [HashAlgorithmProviders.AddProvider(OtpAlgorithm, KeyedHashAlgorithm)](simpleotp.hashalgorithmproviders#addproviderotpalgorithm-keyedhashalgorithm) to register an implementation.

### **Compute(Int64, KeyedHashAlgorithm)**

Computes the OTP code for the specified counter value using provided hash algorithm.

```csharp
protected int Compute(long counter, KeyedHashAlgorithm hashAlgorithm)
```

#### Parameters

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The counter value to compute the OTP code for.

`hashAlgorithm` KeyedHashAlgorithm<br>
The hash algorithm to use for computing the OTP code.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The OTP code for the specified counter value.

**Remarks:**

You need to dispose of the `hashAlgorithm` object yourself when you are done using it.
