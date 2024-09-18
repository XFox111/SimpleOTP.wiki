# OtpOptions

Namespace: SimpleOTP.DependencyInjection

Provides options for the One-Time Password service.

```csharp
public class OtpOptions
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [OtpOptions](simpleotp.dependencyinjection.otpoptions)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [RequiredMemberAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.requiredmemberattribute)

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

### **ToleranceSpan**

The tolerance span for the OTP codes validation.

```csharp
public ToleranceSpan ToleranceSpan { get; set; }
```

#### Property Value

ToleranceSpan<br>

### **CustomProperties**

Custom properties to place in OTP URIs.

```csharp
public NameValueCollection CustomProperties { get; }
```

#### Property Value

NameValueCollection<br>

## Constructors

### **OtpOptions()**

#### Caution

Constructors of types with required members are not supported in this version of your compiler.

---

```csharp
public OtpOptions()
```
