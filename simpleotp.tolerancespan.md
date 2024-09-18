# ToleranceSpan

Namespace: SimpleOTP

Represents a span of tolerance values used in OTP (One-Time Password) validation.

```csharp
public struct ToleranceSpan
```

Inheritance [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object) → [ValueType](https://docs.microsoft.com/en-us/dotnet/api/system.valuetype) → [ToleranceSpan](simpleotp.tolerancespan)<br>
Implements [IEquatable&lt;ToleranceSpan&gt;](https://docs.microsoft.com/en-us/dotnet/api/system.iequatable-1)<br>
Attributes [IsReadOnlyAttribute](https://docs.microsoft.com/en-us/dotnet/api/system.runtime.compilerservices.isreadonlyattribute)

## Properties

### **Default**

Gets the default recommended [ToleranceSpan](simpleotp.tolerancespan) value.

```csharp
public static ToleranceSpan Default { get; }
```

#### Property Value

[ToleranceSpan](simpleotp.tolerancespan)<br>
The default [ToleranceSpan](simpleotp.tolerancespan) value: 1 counter/period ahead and behind.

### **Behind**

Gets the number of tolerance values behind the current value.

```csharp
public int Behind { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **Ahead**

Gets the number of tolerance values ahead of the current value.

```csharp
public int Ahead { get; set; }
```

#### Property Value

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

## Constructors

### **ToleranceSpan(Int32, Int32)**

Represents a span of tolerance values used in OTP (One-Time Password) validation.

```csharp
ToleranceSpan(int behind, int ahead)
```

#### Parameters

`behind` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of periods/counter values behind the current value.

`ahead` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The number of periods/counter values ahead of the current value.

### **ToleranceSpan(Int32)**

Initializes a new instance of the [ToleranceSpan](simpleotp.tolerancespan) struct with the specified tolerance value.
 The [ToleranceSpan.Behind](simpleotp.tolerancespan#behind) and [ToleranceSpan.Ahead](simpleotp.tolerancespan#ahead) properties will be set to the same value.

```csharp
ToleranceSpan(int tolerance)
```

#### Parameters

`tolerance` [Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>
The tolerance value to set for both [ToleranceSpan.Behind](simpleotp.tolerancespan#behind) and [ToleranceSpan.Ahead](simpleotp.tolerancespan#ahead).

## Methods

### **Equals(ToleranceSpan)**

```csharp
bool Equals(ToleranceSpan other)
```

#### Parameters

`other` [ToleranceSpan](simpleotp.tolerancespan)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **Equals(Object)**

```csharp
bool Equals(object obj)
```

#### Parameters

`obj` [Object](https://docs.microsoft.com/en-us/dotnet/api/system.object)<br>

#### Returns

[Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean)<br>

### **GetHashCode()**

```csharp
int GetHashCode()
```

#### Returns

[Int32](https://docs.microsoft.com/en-us/dotnet/api/system.int32)<br>

### **ToString()**

Returns the string representation of the [ToleranceSpan](simpleotp.tolerancespan) struct.

```csharp
string ToString()
```

#### Returns

[String](https://docs.microsoft.com/en-us/dotnet/api/system.string)<br>
The string representation of the [ToleranceSpan](simpleotp.tolerancespan) struct.
