Namespace: `SimpleOTP.Helpers`

Assembly: `SimpleOTP.dll`

Generate OTP secret key.
```csharp
public static string GenerateSecret(int length = 160);
```
### Parameters
`length` `Int32`

Length of the key in bits

It should belong to [128-160] bit span

Default is: 160 bits.

### Returns
Base32 encoded alphanumeric string with length form 16 to 20 characters.

### Remarks
CURRENTLY THIS GENERATOR WORKS CORRECTLY ONLY WITH 160-BIT LENGTHS. Set `length` at your own risk.