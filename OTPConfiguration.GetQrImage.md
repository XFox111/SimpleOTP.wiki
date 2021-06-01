Namespace: `SimpleOTP.Models`

Assembly: `SimpleOTP.dll`

Generates QR code image for current configuration with Google Chart API.
```csharp
public async Task<string> GetQrImage(int qrCodeSize = 300, int requestTimeout = 30);
```
### Parameters
`qrCodeSize` `Int32`

QR code image size in pixels.

`requestTimeout` `Int32`

Web request timeout in seconds.

### Returns
string-encoded PNG image.