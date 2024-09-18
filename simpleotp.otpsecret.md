# OtpSecret

Namespace: SimpleOTP

Represents a one-time password secret.

```csharp
public class OtpSecret : System.IEquatable`1[[SimpleOTP.OtpSecret, SimpleOTP, Version=2.0.0.0, Culture=neutral, PublicKeyToken=null]], System.IEquatable`1[[System.Byte[], System.Private.CoreLib, Version=8.0.0.0, Culture=neutral, PublicKeyToken=7cec85d7bea7798e]], System.Xml.Serialization.IXmlSerializable, System.IDisposable
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [OtpSecret](simpleotp.otpsecret)<br>
Implements [IEquatable&lt;OtpSecret&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), [IEquatable&lt;Byte[]&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1), IXmlSerializable, [IDisposable](https://docs.microsoft.com/en-us/dotnet/api/system.idisposable)<br>
Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute), [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), JsonConverterAttribute

## Properties

### **DefaultEncoder**

Gets or sets the default encoder for parsing/encoding/serializing secrets.

```csharp
public static IEncoder DefaultEncoder { get; set; }
```

#### Property Value

[IEncoder](simpleotp.encoding.iencoder)<br>

## Constructors

### **OtpSecret()**

Initializes a new instance of the [OtpSecret](simpleotp.otpsecret) class with a default length of 20 bytes (160 bits).

```csharp
public OtpSecret()
```

### **OtpSecret(Int32)**

Initializes a new instance of the [OtpSecret](simpleotp.otpsecret) class with a random secret of the specified length.

```csharp
public OtpSecret(int length)
```

#### Parameters

`length` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The length of the secret in bytes.

#### Exceptions

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception)<br>
`length` is less than 1.

**Remarks:**

20 bytes (160 bits) is the recommended key length specified by RFC 4226.
 Minimal recommended length is 16 bytes (128 bits).

### **OtpSecret(Byte[])**

Initializes a new instance of the [OtpSecret](simpleotp.otpsecret) class from a byte array.

```csharp
public OtpSecret(Byte[] secret)
```

#### Parameters

`secret` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
The byte array.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`secret` is `null` or empty.

### **OtpSecret(String)**

Initializes a new instance of the [OtpSecret](simpleotp.otpsecret) class from a Base32-encoded string (RFC 4648 §6).

```csharp
public OtpSecret(string secret)
```

#### Parameters

`secret` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Base32-encoded string.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`secret` is `null`.

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
`secret` is empty or contains invalid characters or only whitespace.

### **OtpSecret(String, IEncoder)**

Initializes a new instance of the [OtpSecret](simpleotp.otpsecret) class from an encoded string.

```csharp
public OtpSecret(string secret, IEncoder encoder)
```

#### Parameters

`secret` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The encoded string.

`encoder` [IEncoder](simpleotp.encoding.iencoder)<br>
The encoder.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`secret` is `null` or empty.

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
`secret` is empty or contains invalid characters or only whitespace.

## Methods

### **ToString()**

Returns the Base32-encoded string representation of the current [OtpSecret](simpleotp.otpsecret) object.

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Base32-encoded string representation of the current [OtpSecret](simpleotp.otpsecret) object.

### **ToString(IEncoder)**

Returns the string representation of the current [OtpSecret](simpleotp.otpsecret) object.

```csharp
public string ToString(IEncoder encoder)
```

#### Parameters

`encoder` [IEncoder](simpleotp.encoding.iencoder)<br>
The encoder.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string representation of the current [OtpSecret](simpleotp.otpsecret) object.

### **Equals(OtpSecret)**

```csharp
public bool Equals(OtpSecret other)
```

#### Parameters

`other` [OtpSecret](simpleotp.otpsecret)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(Object)**

```csharp
public bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(Byte[])**

```csharp
public bool Equals(Byte[] other)
```

#### Parameters

`other` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **GetHashCode()**

```csharp
public int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Dispose()**

```csharp
public void Dispose()
```

### **GetSchema()**

```csharp
public XmlSchema GetSchema()
```

#### Returns

XmlSchema<br>

### **ReadXml(XmlReader)**

```csharp
public void ReadXml(XmlReader reader)
```

#### Parameters

`reader` XmlReader<br>

### **WriteXml(XmlWriter)**

```csharp
public void WriteXml(XmlWriter writer)
```

#### Parameters

`writer` XmlWriter<br>

### **CreateCopy(OtpSecret)**

Creates a copy of the specified [OtpSecret](simpleotp.otpsecret) object.

```csharp
public static OtpSecret CreateCopy(OtpSecret source)
```

#### Parameters

`source` [OtpSecret](simpleotp.otpsecret)<br>
The [OtpSecret](simpleotp.otpsecret) object to copy.

#### Returns

[OtpSecret](simpleotp.otpsecret)<br>
A copy of the specified [OtpSecret](simpleotp.otpsecret) object.

### **CreateNew()**

Creates a new random [OtpSecret](simpleotp.otpsecret) object with a default length of 20 bytes.

```csharp
public static OtpSecret CreateNew()
```

#### Returns

[OtpSecret](simpleotp.otpsecret)<br>
A new random [OtpSecret](simpleotp.otpsecret) object.

**Remarks:**

20 bytes (160 bits) is the recommended key length specified by RFC 4226.
 Minimal recommended length is 16 bytes (128 bits).

### **CreateNew(Int32)**

Creates a new random [OtpSecret](simpleotp.otpsecret) object with the specified length.

```csharp
public static OtpSecret CreateNew(int length)
```

#### Parameters

`length` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The length of the secret in bytes.

#### Returns

[OtpSecret](simpleotp.otpsecret)<br>
A new random [OtpSecret](simpleotp.otpsecret) object.

#### Exceptions

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception)<br>
`length` is less than 1.

**Remarks:**

20 bytes (160 bits) is the recommended key length specified by RFC 4226.
 Minimal recommended length is 16 bytes (128 bits).

### **Parse(String)**

Parses a Base32-encoded string into an [OtpSecret](simpleotp.otpsecret) object.

```csharp
public static OtpSecret Parse(string secret)
```

#### Parameters

`secret` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Base32-encoded string.

#### Returns

[OtpSecret](simpleotp.otpsecret)<br>
An [OtpSecret](simpleotp.otpsecret) object.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`secret` is `null`.

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
`secret` is empty or contains invalid characters or only whitespace.

### **Parse(String, IEncoder)**

Parses a Base32-encoded string into an [OtpSecret](simpleotp.otpsecret) object.

```csharp
public static OtpSecret Parse(string secret, IEncoder encoder)
```

#### Parameters

`secret` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Base32-encoded string.

`encoder` [IEncoder](simpleotp.encoding.iencoder)<br>
The encoder.

#### Returns

[OtpSecret](simpleotp.otpsecret)<br>
An [OtpSecret](simpleotp.otpsecret) object.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`secret` is `null`.

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
`secret` is empty or contains invalid characters or only whitespace.

### **TryParse(String, OtpSecret&)**

Tries to parse a Base32-encoded string into an [OtpSecret](simpleotp.otpsecret) object.

```csharp
public static bool TryParse(string secret, OtpSecret& otpSecret)
```

#### Parameters

`secret` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Base32-encoded string.

`otpSecret` [OtpSecret&](simpleotp.otpsecret&)<br>
When this method returns, contains the [OtpSecret](simpleotp.otpsecret) object, if the conversion succeeded, or `default` if the conversion failed.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if `secret` was converted successfully; otherwise, `false`.

### **TryParse(String, IEncoder, OtpSecret&)**

Tries to parse a Base32-encoded string into an [OtpSecret](simpleotp.otpsecret) object.

```csharp
public static bool TryParse(string secret, IEncoder encoder, OtpSecret& otpSecret)
```

#### Parameters

`secret` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Base32-encoded string.

`encoder` [IEncoder](simpleotp.encoding.iencoder)<br>
The encoder.

`otpSecret` [OtpSecret&](simpleotp.otpsecret&)<br>
When this method returns, contains the [OtpSecret](simpleotp.otpsecret) object, if the conversion succeeded, or `default` if the conversion failed.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if `secret` was converted successfully; otherwise, `false`.

### **FromBytes(Byte[])**

Creates a new [OtpSecret](simpleotp.otpsecret) object from a byte array.

```csharp
public static OtpSecret FromBytes(Byte[] secret)
```

#### Parameters

`secret` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
The byte array.

#### Returns

[OtpSecret](simpleotp.otpsecret)<br>
An [OtpSecret](simpleotp.otpsecret) object.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
`secret` is `null`.

[ArgumentOutOfRangeException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentoutofrangeexception)<br>
`secret` is empty.
