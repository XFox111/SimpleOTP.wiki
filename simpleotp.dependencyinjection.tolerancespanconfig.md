# ToleranceSpanConfig

Namespace: SimpleOTP.DependencyInjection

Configuration for the tolerance span.

```csharp
public class ToleranceSpanConfig
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ToleranceSpanConfig](simpleotp.dependencyinjection.tolerancespanconfig)

## Properties

### **Behind**

The number of periods/counter values behind the current value.

```csharp
public int Behind { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Ahead**

The number of periods/counter values ahead of the current value.

```csharp
public int Ahead { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Constructors

### **ToleranceSpanConfig()**

```csharp
public ToleranceSpanConfig()
```
