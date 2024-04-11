
# 2FA Using Authenticator

## Nugest Packages Needed
- Otp.NET" Version="1.3.0"
- QRCoder Version="1.4.3"

### Code to Generate Barcode

```csharp
public readonly string secretKey = "JBSWY3DPEHPK3PXP";
public void GenerateQRCode()
{
    // Generate the QR code for the user to scan
    var qrCodeGenerator = new QRCodeGenerator();
    var qrCodeData = qrCodeGenerator.CreateQrCode($"otpauth://totp/YourAppName:ujjwalsud@gmail.com?secret=${secretKey}&issuer=YourAppName", QRCodeGenerator.ECCLevel.Q);
    
    //$"otpauth://totp/Example:alice@google.com?secret=JBSWY3DPEHPK3PXP&issuer=Example"
    //Example
    //$"otpauth://totp/YourAppName:YourUserName?secret={secretKey}&issuer=YourAppName"

    var qrCode = new PngByteQRCode(qrCodeData);
    byte[] qrCodeImage = qrCode.GetGraphic(20);

    System.IO.File.WriteAllBytes(@"C:\sadfdfsdfsdfsf.png", qrCodeImage);
}

// Validate Pin
public bool ValidateTwoFactorPin(string twoFactorCode)
{
    // Decode the secret key from base32
    var keyBytes = Base32Encoding.ToBytes(secretKey);

    // Generate the TOTP using the secret key and current time
    var totp = new Totp(keyBytes);
    var generatedOTP =  totp.ComputeTotp();            

    // Compare the user-provided OTP with the generated TOTP
    //return userOTP == generatedOTP;
    return true;
}
```


