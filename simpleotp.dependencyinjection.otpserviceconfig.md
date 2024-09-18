# OtpServiceConfig

Namespace: SimpleOTP.DependencyInjection

Configuration for the One-Time Password service.

```csharp
public class OtpServiceConfig
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [OtpServiceConfig](simpleotp.dependencyinjection.otpserviceconfig)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute)

## Properties

### **Issuer**

The name of the issuer.

```csharp
public string Issuer { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

### **IssuerDomain**

The issuer domain.

```csharp
public string IssuerDomain { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

**Remarks:**

IMPORTANT: Using this property will imply adherence to the Apple specification.

### **Algorithm**

The algorithm to use.

```csharp
public OtpAlgorithm Algorithm { get; set; }
```

#### Property Value

OtpAlgorithm<br>

### **Digits**

The number of digits in the OTP code.

```csharp
public int Digits { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Period**

The number of seconds between each OTP code.

```csharp
public int Period { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Type**

The type of One-Time Password to generate.

```csharp
public OtpType Type { get; set; }
```

#### Property Value

OtpType<br>

### **UriFormat**

The format of OTP URIs.

```csharp
public OtpUriFormat UriFormat { get; set; }
```

#### Property Value

OtpUriFormat<br>

### **MinimalUri**

Whether to use minimal URI formatting (only required, or altered properties are included), or full URI formatting.

```csharp
public bool MinimalUri { get; set; }
```

#### Property Value

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **ToleranceSpan**

The tolerance span for the OTP codes validation.

```csharp
public ToleranceSpanConfig ToleranceSpan { get; set; }
```

#### Property Value

[ToleranceSpanConfig](simpleotp.dependencyinjection.tolerancespanconfig)<br>

### **CustomProperties**

Custom properties to place in OTP URIs.

```csharp
public Dictionary<string, string> CustomProperties { get; }
```

#### Property Value

[Dictionary&lt;String, String&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2)<br>

## Constructors

### **OtpServiceConfig()**

```csharp
public OtpServiceConfig()
```
