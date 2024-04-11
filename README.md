# 2fa-using-authenticator
2fa Using authenticator

Nugest Packages needed
 - <PackageReference Include="Otp.NET" Version="1.3.0" />
 - <PackageReference Include="QRCoder" Version="1.4.3" />

Code to generate Barcode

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

Validate Pin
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


-- Flow how we should implement in our system
>> Secret Key -- in config 
>> On the Personal details screen add a new button called - "Enable 2Factor Authentication"
   Clicking on that will display the barcode based on the User
   $"otpauth://totp/WurkForce:users - emailaddress or username?secret={secretKey}&issuer=WurkForce"
   Once scanned user will enter the key and validate it
   once validated display a success message
>> After that when the user logins and if this is enabled system will prompt the user to enter the number before proceeding


