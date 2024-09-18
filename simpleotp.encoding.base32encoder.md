# Base32Encoder

Namespace: SimpleOTP.Encoding

Provides methods for encoding and decoding data using the RFC 4648 Base32 standard alphabet.

```csharp
public class Base32Encoder : IEncoder
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [Base32Encoder](simpleotp.encoding.base32encoder)<br>
Implements [IEncoder](simpleotp.encoding.iencoder)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **Instance**

Gets the singleton instance of the [Base32Encoder](simpleotp.encoding.base32encoder) class.

```csharp
public static Base32Encoder Instance { get; }
```

#### Property Value

[Base32Encoder](simpleotp.encoding.base32encoder)<br>

### **Scheme**

```csharp
public string Scheme { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Constructors

### **Base32Encoder()**

```csharp
public Base32Encoder()
```

## Methods

### **EncodeBytes(Byte[])**

Converts a byte array to a Base32 string representation.

```csharp
public string EncodeBytes(Byte[] bytes)
```

#### Parameters

`bytes` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
The byte array to convert.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Base32 string representation of the byte array.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
Thrown when parameter is null.

### **GetBytes(String)**

Converts a Base32 encoded string to a byte array.

```csharp
public Byte[] GetBytes(string inArray)
```

#### Parameters

`inArray` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Base32 encoded string to convert.

#### Returns

[Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
The byte array representation of the Base32 encoded string.

#### Exceptions

[ArgumentNullException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentnullexception)<br>
Thrown when parameter is null.

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Thrown when `inArray` is empty, whitespace, or contains invalid characters.

**Remarks:**

Trailing bits are ignored (e.g. AAAR will be treated as AAAQ - 0x00 0x01).

### **CharToValue(Char)**

Converts a Base32 character to its numeric value.

```csharp
protected int CharToValue(char c)
```

#### Parameters

`c` [Char](https://docs.microsoft.com/en-us/dotnet/api/system.char)<br>
The Base32 character to convert.

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The numeric value of the Base32 character.

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Thrown when `c` is not a valid Base32 character.

### **ValueToChar(Int32)**

Converts a numeric value to its Base32 character.

```csharp
protected char ValueToChar(int value)
```

#### Parameters

`value` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The numeric value to convert.

#### Returns

[Char](https://docs.microsoft.com/en-us/dotnet/api/system.char)<br>
The Base32 character corresponding to the numeric value.

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Thrown when `value` is not a valid Base32 value.
