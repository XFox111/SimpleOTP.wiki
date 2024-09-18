# OtpAlgorithmJsonConverter

Namespace: SimpleOTP.Converters

Provides a JSON converter for [OtpAlgorithm](simpleotp.otpalgorithm).

```csharp
public class OtpAlgorithmJsonConverter : System.Text.Json.Serialization.JsonConverter`1[[SimpleOTP.OtpAlgorithm, SimpleOTP, Version=2.0.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → JsonConverter → JsonConverter&lt;OtpAlgorithm&gt; → [OtpAlgorithmJsonConverter](simpleotp.converters.otpalgorithmjsonconverter)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **HandleNull**

```csharp
public bool HandleNull { get; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Type**

```csharp
public Type Type { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

## Constructors

### **OtpAlgorithmJsonConverter()**

```csharp
public OtpAlgorithmJsonConverter()
```

## Methods

### **Read(Utf8JsonReader&, Type, JsonSerializerOptions)**

```csharp
public OtpAlgorithm Read(Utf8JsonReader& reader, Type typeToConvert, JsonSerializerOptions options)
```

#### Parameters

`reader` Utf8JsonReader&<br>

`typeToConvert` [Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

`options` JsonSerializerOptions<br>

#### Returns

[OtpAlgorithm](simpleotp.otpalgorithm)<br>

### **Write(Utf8JsonWriter, OtpAlgorithm, JsonSerializerOptions)**

```csharp
public void Write(Utf8JsonWriter writer, OtpAlgorithm value, JsonSerializerOptions options)
```

#### Parameters

`writer` Utf8JsonWriter<br>

`value` [OtpAlgorithm](simpleotp.otpalgorithm)<br>

`options` JsonSerializerOptions<br>
