# OtpConfig

Namespace: SimpleOTP

Represents the configuration for a One-Time Password (OTP).

```csharp
public class OtpConfig : System.Xml.Serialization.IXmlSerializable, System.IEquatable`1[[SimpleOTP.OtpConfig, SimpleOTP, Version=2.0.0.0, Culture=neutral, PublicKeyToken=null]]
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [OtpConfig](simpleotp.otpconfig)<br>
Implements IXmlSerializable, [IEquatable&lt;OtpConfig&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [SerializableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.serializableattribute), [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), JsonConverterAttribute

## Properties

### **EqualityContract**

```csharp
protected Type EqualityContract { get; }
```

#### Property Value

[Type](https://docs.microsoft.com/en-us/dotnet/api/system.type)<br>

### **Type**

Gets or sets the type of the OTP.

```csharp
public OtpType Type { get; set; }
```

#### Property Value

[OtpType](simpleotp.otptype)<br>
Default is: [OtpType.Totp](simpleotp.otptype#totp)

**Remarks:**

Internet-Draft.<br>IMPORTANT: Some authenticators do not support [OtpType.Hotp](simpleotp.otptype#hotp).

### **IssuerLabel**

Gets or sets the issuer label prefix of the OTP.

```csharp
public string IssuerLabel { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

**Remarks:**

- 
- 
- 

Internet-Draft.

### **Label**

Gets or sets the label of the OTP.

```csharp
public string Label { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

**Remarks:**

Internet-Draft.

### **Secret**

Gets or sets the secret of the OTP.

```csharp
public OtpSecret Secret { get; set; }
```

#### Property Value

[OtpSecret](simpleotp.otpsecret)<br>
Default: 160-bit key. Minimal recommended: 128 bits

**Remarks:**

Internet-Draft

### **Algorithm**

Gets or sets the hashing algorithm of the OTP.

```csharp
public OtpAlgorithm Algorithm { get; set; }
```

#### Property Value

[OtpAlgorithm](simpleotp.otpalgorithm)<br>
Default: [OtpAlgorithm.SHA1](simpleotp.otpalgorithm#sha1)

**Remarks:**

Internet-Draft<br>IMPORTANT: Some authenticators do not support algorithms other than [OtpAlgorithm.SHA1](simpleotp.otpalgorithm#sha1).

### **Issuer**

Gets or sets the issuer of the OTP. Optional.

```csharp
public string Issuer { get; set; }
```

#### Property Value

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

**Remarks:**

- 
- 

Internet-Draft

### **Digits**

Gets or sets the number of digits of the OTP codes.

```csharp
public int Digits { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Default: 6. Recommended: 6 or 8

**Remarks:**

Internet-Draft<br>IMPORTANT: Some authenticators do not support digits other than 6.

### **Counter**

Gets or sets the counter of the OTP. Required for [OtpType.Hotp](simpleotp.otptype#hotp). Ignored for [OtpType.Totp](simpleotp.otptype#totp).

```csharp
public long Counter { get; set; }
```

#### Property Value

[Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
Default: 0

**Remarks:**

Internet-Draft<br>IMPORTANT: Some authenticators do not support [OtpType.Hotp](simpleotp.otptype#hotp).

### **Period**

Gets or sets the period of the OTP in seconds. Optional for [OtpType.Totp](simpleotp.otptype#totp). Ignored for [OtpType.Hotp](simpleotp.otptype#hotp).

```csharp
public int Period { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
Default: 30

**Remarks:**

Internet-Draft<br>IMPORTANT: Some authenticators support only periods of 30 seconds.

### **CustomProperties**

Gets the custom vendor-specified properties of the current OTP configuration.

```csharp
public NameValueCollection CustomProperties { get; }
```

#### Property Value

NameValueCollection<br>

**Remarks:**

If set, reserved keys
 `issuer, digits, counter, secret, period and algorithm`
 will be removed from the [OtpConfig.CustomProperties](simpleotp.otpconfig#customproperties) upon it's serialization to URI.<br>Internet-Draft

## Constructors

### **OtpConfig(String)**

Initializes a new instance of the [OtpConfig](simpleotp.otpconfig) class.

```csharp
public OtpConfig(string label)
```

#### Parameters

`label` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The label of the OTP config.

### **OtpConfig(String, String)**

Initializes a new instance of the [OtpConfig](simpleotp.otpconfig) class.

```csharp
public OtpConfig(string label, string issuer)
```

#### Parameters

`label` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The label of the OTP config.

`issuer` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The issuer of the OTP config.

### **OtpConfig(String, OtpSecret)**

Initializes a new instance of the [OtpConfig](simpleotp.otpconfig) class.

```csharp
public OtpConfig(string label, OtpSecret secret)
```

#### Parameters

`label` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The label of the OTP config.

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret of the OTP config.

### **OtpConfig(String, String, OtpSecret)**

Initializes a new instance of the [OtpConfig](simpleotp.otpconfig) class.

```csharp
public OtpConfig(string label, string issuer, OtpSecret secret)
```

#### Parameters

`label` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The label of the OTP config.

`issuer` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The issuer of the OTP config.

`secret` [OtpSecret](simpleotp.otpsecret)<br>
The secret of the OTP config.

### **OtpConfig(Uri)**

Initializes a new instance of the [OtpConfig](simpleotp.otpconfig) class.

```csharp
public OtpConfig(Uri uri)
```

#### Parameters

`uri` Uri<br>
The URI of the OTP config.

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Provided URI is not valid (missing required values or has invalid required values).

### **OtpConfig(Uri, IEncoder)**

Initializes a new instance of the [OtpConfig](simpleotp.otpconfig) class.

```csharp
public OtpConfig(Uri uri, IEncoder encoder)
```

#### Parameters

`uri` Uri<br>
The URI of the OTP config.

`encoder` [IEncoder](simpleotp.encoding.iencoder)<br>
The encoder used to decode the secret.

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Provided URI is not valid (missing required values or has invalid required values).

### **OtpConfig(OtpConfig)**

```csharp
protected OtpConfig(OtpConfig original)
```

#### Parameters

`original` [OtpConfig](simpleotp.otpconfig)<br>

## Methods

### **ToUri()**

Converts the current [OtpConfig](simpleotp.otpconfig) object to a  object.

```csharp
public Uri ToUri()
```

#### Returns

Uri<br>
A  object representing the current [OtpConfig](simpleotp.otpconfig) object.

**Remarks:**

Uses minimal Google specified formatting ([OtpUriFormat.Minimal](simpleotp.otpuriformat#minimal) | [OtpUriFormat.Google](simpleotp.otpuriformat#google)).

### **ToUri(OtpUriFormat)**

Converts the current [OtpConfig](simpleotp.otpconfig) object to a  object.

```csharp
public Uri ToUri(OtpUriFormat format)
```

#### Parameters

`format` [OtpUriFormat](simpleotp.otpuriformat)<br>
A bitwise combination of the enumeration values that specifies the format of the URI.

#### Returns

Uri<br>
A  object representing the current [OtpConfig](simpleotp.otpconfig) object.

### **IsValid(String&, OtpUriFormat)**

Returns if the specified [OtpConfig](simpleotp.otpconfig) object is valid.

```csharp
public void IsValid(String& error, OtpUriFormat format)
```

#### Parameters

`error` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>
The error message returned if the [OtpConfig](simpleotp.otpconfig) object is invalid.

`format` [OtpUriFormat](simpleotp.otpuriformat)<br>
The [OtpUriFormat](simpleotp.otpuriformat) to use for validation.

### **ToString()**

```csharp
public string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>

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

### **ParseUri(Uri)**

Parses the specified URI into an [OtpConfig](simpleotp.otpconfig) object.

```csharp
public static OtpConfig ParseUri(Uri uri)
```

#### Parameters

`uri` Uri<br>
The URI to parse.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
An [OtpConfig](simpleotp.otpconfig) object parsed from the specified URI.

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Provided URI is not valid (missing required values or has invalid required values).

### **ParseUri(Uri, IEncoder)**

Initializes a new instance of the [OtpConfig](simpleotp.otpconfig) class.

```csharp
public static OtpConfig ParseUri(Uri uri, IEncoder encoder)
```

#### Parameters

`uri` Uri<br>
The URI of the OTP.

`encoder` [IEncoder](simpleotp.encoding.iencoder)<br>
The encoder used to decode the secret.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Provided URI is not valid (missing required values or has invalid required values).

### **ParseUri(String)**

Parses the specified URI into an [OtpConfig](simpleotp.otpconfig) object.

```csharp
public static OtpConfig ParseUri(string uri)
```

#### Parameters

`uri` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The URI to parse.

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
An [OtpConfig](simpleotp.otpconfig) object parsed from the specified URI.

#### Exceptions

[ArgumentException](https://docs.microsoft.com/en-us/dotnet/api/system.argumentexception)<br>
Provided URI is not valid (missing required values or has invalid required values).

T:System.UriFormatException<br>
Provided URI is not valid (missing required values or has invalid required values).

### **TryParseUri(Uri, OtpConfig&)**

Tries to parse the specified URI into an [OtpConfig](simpleotp.otpconfig) object.

```csharp
public static bool TryParseUri(Uri uri, OtpConfig& config)
```

#### Parameters

`uri` Uri<br>
The URI to parse.

`config` [OtpConfig&](simpleotp.otpconfig&)<br>
When this method returns, contains the [OtpConfig](simpleotp.otpconfig) object parsed from the specified URI, if the conversion succeeded, or `null` if the conversion failed.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the conversion succeeded; otherwise, `false`.

### **TryParseUri(String, OtpConfig&)**

Tries to parse the specified URI into an [OtpConfig](simpleotp.otpconfig) object.

```csharp
public static bool TryParseUri(string uri, OtpConfig& config)
```

#### Parameters

`uri` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The URI to parse.

`config` [OtpConfig&](simpleotp.otpconfig&)<br>
When this method returns, contains the [OtpConfig](simpleotp.otpconfig) object parsed from the specified URI, if the conversion succeeded, or `null` if the conversion failed.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the conversion succeeded; otherwise, `false`.

### **Validate(OtpConfig, String&, OtpUriFormat)**

Returns if the specified [OtpConfig](simpleotp.otpconfig) object is valid.

```csharp
public static bool Validate(OtpConfig config, String& error, OtpUriFormat format)
```

#### Parameters

`config` [OtpConfig](simpleotp.otpconfig)<br>
The [OtpConfig](simpleotp.otpconfig) object to validate.

`error` [String&](https://docs.microsoft.com/en-us/dotnet/api/system.string&)<br>
The error message returned if the [OtpConfig](simpleotp.otpconfig) object is invalid.

`format` [OtpUriFormat](simpleotp.otpuriformat)<br>
The [OtpUriFormat](simpleotp.otpuriformat) to use for validation.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the conversion succeeded; otherwise, `false`.

**Remarks:**

The `format` should contain at least one vendor-specific format.

### **PrintMembers(StringBuilder)**

```csharp
protected bool PrintMembers(StringBuilder builder)
```

#### Parameters

`builder` [StringBuilder](https://docs.microsoft.com/en-us/dotnet/api/system.text.stringbuilder)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **GetHashCode()**

```csharp
public int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Equals(Object)**

```csharp
public bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(OtpConfig)**

```csharp
public bool Equals(OtpConfig other)
```

#### Parameters

`other` [OtpConfig](simpleotp.otpconfig)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **&lt;Clone&gt;$()**

```csharp
public OtpConfig <Clone>$()
```

#### Returns

[OtpConfig](simpleotp.otpconfig)<br>
