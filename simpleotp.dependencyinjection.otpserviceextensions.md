# OtpServiceExtensions

Namespace: SimpleOTP.DependencyInjection

Extension methods for the One-Time Password service.

```csharp
public static class OtpServiceExtensions
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [OtpServiceExtensions](simpleotp.dependencyinjection.otpserviceextensions)<br>
Attributes [NullableContextAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullablecontextattribute), [NullableAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.nullableattribute), [ExtensionAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.extensionattribute)

## Methods

### **AddAuthenticator(IServiceCollection, String)**

Adds the One-Time Password service to the service collection.

```csharp
public static IServiceCollection AddAuthenticator(IServiceCollection services, string issuerName)
```

#### Parameters

`services` IServiceCollection<br>
The service collection.

`issuerName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The issuer/application/service name.

#### Returns

IServiceCollection<br>
A reference to this instance after the operation has completed.

### **AddAuthenticator(IServiceCollection, String, Action&lt;OtpOptions&gt;)**

Adds the One-Time Password service to the service collection.

```csharp
public static IServiceCollection AddAuthenticator(IServiceCollection services, string issuerName, Action<OtpOptions> configure)
```

#### Parameters

`services` IServiceCollection<br>
The service collection.

`issuerName` [String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The issuer/application/service name.

`configure` [Action&lt;OtpOptions&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
The configuration for the One-Time Password service.

#### Returns

IServiceCollection<br>
A reference to this instance after the operation has completed.

### **AddAuthenticator(IServiceCollection, IConfiguration)**

Adds the One-Time Password service to the service collection.

```csharp
public static IServiceCollection AddAuthenticator(IServiceCollection services, IConfiguration configuration)
```

#### Parameters

`services` IServiceCollection<br>
The service collection.

`configuration` IConfiguration<br>
The configuration for the One-Time Password service.

#### Returns

IServiceCollection<br>
A reference to this instance after the operation has completed.

### **AddAuthenticator(IServiceCollection, IConfiguration, Action&lt;OtpOptions&gt;)**

Adds the One-Time Password service to the service collection.

```csharp
public static IServiceCollection AddAuthenticator(IServiceCollection services, IConfiguration configuration, Action<OtpOptions> configure)
```

#### Parameters

`services` IServiceCollection<br>
The service collection.

`configuration` IConfiguration<br>
The configuration for the One-Time Password service.

`configure` [Action&lt;OtpOptions&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.action-1)<br>
The configuration for the One-Time Password service.

#### Returns

IServiceCollection<br>
A reference to this instance after the operation has completed.
