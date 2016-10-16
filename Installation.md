You need at least IIS 7.0+ before running the myrtille installer. It installs as a role on Windows Servers and as a feature on others Windows versions.

All releases here: https://github.com/cedrozor/myrtille/releases
- Setup.exe (preferred installation method): setup bootstrapper; automatically download and install .NET 4.0 and Microsoft Visual C++ 2015 redistributables (x86), if not already installed, then install the Myrtille MSI package
- Myrtille.msi: Myrtille MSI package (x86)

## Security
The installer creates a self-signed certificate for myrtille (so you can use it at https://yourserver/myrtille), but you can set your own certificate (if you wish) as follow:
- export your SSL certificate in .PFX format, with the private key
- save it into the myrtille "ssl" folder with the name "PKCS12Cert.pfx"

If not using Google Chrome (client side), see detailed comments regarding the security configuration into the Myrtille "Web.Config" file. You may have to add an exception for the secured websockets port (default 8431) into your browser.

In case of issues, ensure the secured websockets port (default 8431) is not blocked by your firewall (or proxy, reverse proxy, VPN, etc.).

## Configuration
Both the gateway and services have their own .NET config files; the gateway also uses XDT transform files to adapt the settings depending on the current solution configuration.

You may also play with the gateway "js/config.js" file settings to fine tune the configuration depending on your needs.