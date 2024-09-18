# IEncoder

Namespace: SimpleOTP.Encoding

Provides methods for encoding and decoding data using the RFC 4648 Base32 "Extended Hex" alphabet.

```csharp
public interface IEncoder
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Properties

### **Scheme**

Gets the encoding scheme used by the encoder (e.g. `base32` or `base32hex`).

```csharp
public abstract string Scheme { get; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

## Methods

### **EncodeBytes(Byte[])**

Converts a byte array to a Base32 string representation.

```csharp
string EncodeBytes(Byte[] data)
```

#### Parameters

`data` [Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
The byte array to convert.

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Base32 string representation of the byte array.

### **GetBytes(String)**

Converts a Base32 encoded string to a byte array.

```csharp
Byte[] GetBytes(string data)
```

#### Parameters

`data` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The Base32 encoded string to convert.

#### Returns

[Byte[]](https://docs.microsoft.com/en-us/dotnet/api/system.byte)<br>
The byte array representation of the Base32 encoded string.
