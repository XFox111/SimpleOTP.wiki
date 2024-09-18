# OtpCode

Namespace: SimpleOTP

Represents a one-time password (OTP) code.

```csharp
public struct OtpCode
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [OtpCode](simpleotp.otpcode)<br>
Implements [IEquatable&lt;OtpCode&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), IXmlSerializable<br>
Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute), [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [IsReadOnlyAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.isreadonlyattribute), JsonConverterAttribute

## Properties

### **CanExpire**

Gets a value indicating whether the OTP code can expire (`true` for TOTP, `false` for HOTP).

```csharp
public bool CanExpire { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **ExpirationTime**

Gets the expiration time of the OTP code (TOTP only).

```csharp
public Nullable<DateTimeOffset> ExpirationTime { get; }
```

#### Property Value

[Nullable&lt;DateTimeOffset&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>

## Constructors

### **OtpCode(Int32, Int32)**

Initializes a new instance of the [OtpCode](simpleotp.otpcode) struct with the specified value with no expiration time.

```csharp
OtpCode(int code, int digits)
```

#### Parameters

`code` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The value of the OTP code.

`digits` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of digits in the OTP code.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`code` is .

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
`code` is not a valid numeric code.

### **OtpCode(Int32, Int32, Nullable&lt;DateTimeOffset&gt;)**

Initializes a new instance of the [OtpCode](simpleotp.otpcode) struct with the specified value and the expiration time.

```csharp
OtpCode(int code, int digits, Nullable<DateTimeOffset> expirationTime)
```

#### Parameters

`code` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The value of the OTP code.

`digits` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of digits in the OTP code.

`expirationTime` [Nullable&lt;DateTimeOffset&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
The expiration time of the OTP code (TOTP only).

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`code` is .

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
`code` is not a valid numeric code.

### **OtpCode(String)**

Initializes a new instance of the [OtpCode](simpleotp.otpcode) struct with the specified value with no expiration time.

```csharp
OtpCode(string code)
```

#### Parameters

`code` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The value of the OTP code.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`code` is .

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
`code` is not a valid numeric code.

### **OtpCode(String, Nullable&lt;DateTimeOffset&gt;)**

Initializes a new instance of the [OtpCode](simpleotp.otpcode) struct with the specified value and the expiration time.

```csharp
OtpCode(string code, Nullable<DateTimeOffset> expirationTime)
```

#### Parameters

`code` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The value of the OTP code.

`expirationTime` [Nullable&lt;DateTimeOffset&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.nullable-1)<br>
The expiration time of the OTP code (TOTP only).

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`code` is .

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
`code` is not a valid numeric code.

## Methods

### **ToString()**

Returns a string representation of the OTP code.

```csharp
string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
A string representation of the OTP code.

### **ToString(String)**

Returns a string representation of the OTP code.

```csharp
string ToString(string format)
```

#### Parameters

`format` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The format to use.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string representation of the OTP code.

### **Equals(OtpCode)**

```csharp
bool Equals(OtpCode other)
```

#### Parameters

`other` [OtpCode](simpleotp.otpcode)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(Object)**

```csharp
bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(String)**

```csharp
bool Equals(string other)
```

#### Parameters

`other` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **GetHashCode()**

```csharp
int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **GetSchema()**

```csharp
XmlSchema GetSchema()
```

#### Returns

XmlSchema<br>

### **ReadXml(XmlReader)**

```csharp
void ReadXml(XmlReader reader)
```

#### Parameters

`reader` XmlReader<br>

### **WriteXml(XmlWriter)**

```csharp
void WriteXml(XmlWriter writer)
```

#### Parameters

`writer` XmlWriter<br>

### **Parse(String)**

Parses the specified [String](https://docs.microsoft.com/en-us/dotnet/api/system.string) into an [OtpCode](simpleotp.otpcode) object.

```csharp
OtpCode Parse(string code)
```

#### Parameters

`code` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string to parse.

#### Returns

[OtpCode](simpleotp.otpcode)<br>
An [OtpCode](simpleotp.otpcode) object.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`code` is .

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
`code` is not a valid numeric code.

### **TryParse(String, OtpCode&)**

Tries to parse the specified [String](https://docs.microsoft.com/en-us/dotnet/api/system.string) into an [OtpCode](simpleotp.otpcode) object.

```csharp
bool TryParse(string code, OtpCode& result)
```

#### Parameters

`code` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string to parse.

`result` [OtpCode&](simpleotp.otpcode&)<br>
The parsed [OtpCode](simpleotp.otpcode) object.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if `code` was parsed successfully; otherwise, .
