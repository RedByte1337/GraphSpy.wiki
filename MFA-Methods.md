(Documentation incomplete)

## Usage
To use this module, access tokens with an audience of `19db86c3-b2b9-44cc-b339-36da233a3be2` are required. It only seems possible to obtain this using the v2 Oauth2 token endpoint, so make sure to obtain the token through the v2 API by setting the scope to `19db86c3-b2b9-44cc-b339-36da233a3be2/.default openid offline_access`. For the client ID, the 'Microsoft Azure CLI' or 'Microsoft Azure PowerShell' Client IDs will work fine.

_(Note: 'Microsoft Azure CLI' and 'Microsoft Azure PowerShell' are not FOCI Client IDs anymore after restrictions implemented by Microsoft in 2025! You can still use the MFA module, but you will need to rely on non-FOCI clients!)_

![image](https://github.com/user-attachments/assets/3f43ed3b-9c08-4bb5-8aa8-ac6985fd7582)

To add/remove FIDO security keys, you also need a fresh access token with the `ngcmfa` value in the `amr` claim. For all other MFA methods (Authenticator App, TOTP, mobile phone, email, ...), this claim is NOT required.

This claim can be specifically requested during the creation of the device code, and will force the victim user to use MFA during the device code authentication with that code.

An optional checkbox on the device code page can be used to enable this.

![image](https://github.com/user-attachments/assets/0bea9ee2-2032-4011-aa82-f01d565589d9)

Even if the token is valid for longer, this claim only seems to be accepted within the first 15 minutes after the token was issued, so ensure to add your FIDO key within this timeframe!

![image](https://github.com/user-attachments/assets/c4f15a4a-1aa1-4fa3-8600-88bf5025685d)


# Overview

The authentication methods available to the user can first be listed using the reload button. Afterward, registered authentication methods can be removed using the delete icon, or added/replaced using the add/replace icons respectively.

GraphSpy can act as an Authenticator App to generate TOTP codes. This is visible near the bottom half of the page. Once added to an account, just click on the copy icon to automatically copy the currently generated code to your clipboard, and use it when authenticating with the account.

![MFA Methods Overview](https://github.com/RedByte1337/GraphSpy/blob/master/images/mfa_methods_overview.png)
![MFA Methods Overview](https://github.com/RedByte1337/GraphSpy/blob/master/images/mfa_methods_fido.png)
![MFA Methods Overview](https://github.com/RedByte1337/GraphSpy/blob/master/images/mfa_methods_mobile.png)
![MFA Methods Overview](https://github.com/RedByte1337/GraphSpy/blob/master/images/mfa_methods_ms_app.png)

