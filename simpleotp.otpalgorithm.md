# OtpAlgorithm

Namespace: SimpleOTP

Represents the hashing algorithm used for One-Time Passwords.

```csharp
public struct OtpAlgorithm
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [OtpAlgorithm](simpleotp.otpalgorithm)<br>
Implements [IEquatable&lt;OtpAlgorithm&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), IXmlSerializable<br>
Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute), [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [IsReadOnlyAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.isreadonlyattribute), JsonConverterAttribute

## Properties

### **SHA1**

The HMAC-SHA1 hashing algorithm.

```csharp
public static OtpAlgorithm SHA1 { get; }
```

#### Property Value

[OtpAlgorithm](simpleotp.otpalgorithm)<br>

### **SHA256**

The HMAC-SHA256 hashing algorithm.

```csharp
public static OtpAlgorithm SHA256 { get; }
```

#### Property Value

[OtpAlgorithm](simpleotp.otpalgorithm)<br>

### **SHA512**

The HMAC-SHA512 hashing algorithm.

```csharp
public static OtpAlgorithm SHA512 { get; }
```

#### Property Value

[OtpAlgorithm](simpleotp.otpalgorithm)<br>

### **MD5**

The HMAC-MD5 hashing algorithm.

```csharp
public static OtpAlgorithm MD5 { get; }
```

#### Property Value

[OtpAlgorithm](simpleotp.otpalgorithm)<br>

**Remarks:**

This is not a standard algorithm, but it is defined by IIJ specification and recognized by default.<br>Internet Initiative Japan. URI format

## Constructors

### **OtpAlgorithm(String)**

Initializes a new instance of the [OtpAlgorithm](simpleotp.otpalgorithm) struct.

```csharp
OtpAlgorithm(string value)
```

#### Parameters

`value` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The algorithm to use.

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Thrown if `value` is empty or whitespace.

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
Thrown if `value` is .

## Methods

### **Equals(OtpAlgorithm)**

```csharp
bool Equals(OtpAlgorithm other)
```

#### Parameters

`other` [OtpAlgorithm](simpleotp.otpalgorithm)<br>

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

### **Equals(Object)**

```csharp
bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **IsStandard()**

Determines whether the specified [OtpAlgorithm](simpleotp.otpalgorithm) is standard HMAC SHA algorithm (SHA-1, SHA-256 or SHA-512).

```csharp
bool IsStandard()
```

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the specified [OtpAlgorithm](simpleotp.otpalgorithm) is standard; otherwise, .

### **GetHashCode()**

```csharp
int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **ToString()**

Returns the string representation of the [OtpAlgorithm](simpleotp.otpalgorithm) struct.

```csharp
string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string representation of the [OtpAlgorithm](simpleotp.otpalgorithm) struct.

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

### **IsStandard(String)**

Determines whether the specified [OtpAlgorithm](simpleotp.otpalgorithm) is standard HMAC SHA algorithm (SHA-1, SHA-256 or SHA-512).

```csharp
bool IsStandard(string algorithm)
```

#### Parameters

`algorithm` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The algorithm to check.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the specified [OtpAlgorithm](simpleotp.otpalgorithm) is standard; otherwise, .

### **IsStandard(OtpAlgorithm)**

Determines whether the specified [OtpAlgorithm](simpleotp.otpalgorithm) is standard HMAC SHA algorithm (SHA-1, SHA-256 or SHA-512).

```csharp
bool IsStandard(OtpAlgorithm algorithm)
```

#### Parameters

`algorithm` [OtpAlgorithm](simpleotp.otpalgorithm)<br>
The algorithm to check.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
if the specified [OtpAlgorithm](simpleotp.otpalgorithm) is standard; otherwise, .
