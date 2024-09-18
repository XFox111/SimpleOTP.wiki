# Hotp

Namespace: SimpleOTP

Represents a HOTP (HMAC-based One-Time Password) generator.

```csharp
public class Hotp : Otp
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Otp](simpleotp.otp) → [Hotp](simpleotp.hotp)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **Counter**

Gets or sets the counter value used for generating OTP codes.

```csharp
public long Counter { get; set; }
```

#### Property Value

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>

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

### **Hotp(OtpSecret)**

Initializes a new instance of the [Hotp](simpleotp.hotp) class

```csharp
public Hotp(OtpSecret secret)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

### **Hotp(OtpSecret, Int64)**

Initializes a new instance of the [Hotp](simpleotp.hotp) class

```csharp
public Hotp(OtpSecret secret, long counter)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The counter value used for generating OTP codes.

### **Hotp(OtpSecret, Int64, Int32)**

Initializes a new instance of the [Hotp](simpleotp.hotp) class

```csharp
public Hotp(OtpSecret secret, long counter, int digits)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The counter value used for generating OTP codes.

`digits` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of digits in the OTP code.

### **Hotp(OtpSecret, Int64, OtpAlgorithm)**

Initializes a new instance of the [Hotp](simpleotp.hotp) class

```csharp
public Hotp(OtpSecret secret, long counter, OtpAlgorithm algorithm)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The counter value used for generating OTP codes.

`algorithm` [OtpAlgorithm](simpleotp.otpalgorithm)<br>
The algorithm used for generating OTP codes.

### **Hotp(OtpSecret, Int64, OtpAlgorithm, Int32)**

Initializes a new instance of the [Hotp](simpleotp.hotp) class

```csharp
public Hotp(OtpSecret secret, long counter, OtpAlgorithm algorithm, int digits)
```

#### Parameters

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret key used for generating OTP codes.

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The counter value used for generating OTP codes.

`algorithm` [OtpAlgorithm](simpleotp.otpalgorithm)<br>
The algorithm used for generating OTP codes.

`digits` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of digits in the OTP code.

## Methods

### **GetCounter()**

Gets the current counter value.

```csharp
protected long GetCounter()
```

#### Returns

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
The current counter value.
