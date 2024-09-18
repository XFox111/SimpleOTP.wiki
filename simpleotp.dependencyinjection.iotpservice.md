# IOtpService

Namespace: SimpleOTP.DependencyInjection

Provides methods for generating and validating One-Time Passwords.

```csharp
public interface IOtpService
```

Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute)

## Methods

### **CreateUri(String, OtpSecret, Int64)**

Creates an OTP URI for specified user and secret.

```csharp
Uri CreateUri(string username, OtpSecret secret, long counter)
```

#### Parameters

`username` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The username of the user.

`secret` OtpSecret<br>
The secret to use.

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
(only for HOTP) The counter to use.

#### Returns

Uri<br>
The generated URI.

### **GenerateCode(OtpSecret, Int64)**

Creates an OTP code for specified user and secret.

```csharp
OtpCode GenerateCode(OtpSecret secret, long counter)
```

#### Parameters

`secret` OtpSecret<br>
The secret to use.

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
(only for HOTP) The counter to use.

#### Returns

OtpCode<br>

### **ValidateCode(OtpCode, OtpSecret, Int32&, Int64)**

Validates an OTP code for specified user and secret.

```csharp
bool ValidateCode(OtpCode code, OtpSecret secret, Int32& resyncValue, long counter)
```

#### Parameters

`code` OtpCode<br>
The code to validate.

`secret` OtpSecret<br>
The secret to use.

`resyncValue` [Int32&](https://docs.microsoft.com/en-us/dotnet/api/system.int32&)<br>
The resync value. Shows how much the code is ahead or behind the current counter value.

`counter` [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64)<br>
(only for HOTP) The counter to use.

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>
`true` if the code is valid; otherwise, `false`.
