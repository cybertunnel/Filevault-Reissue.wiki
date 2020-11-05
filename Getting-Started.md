# Prerequisites
To get started you need a few things:
- Filevault Recovery Key redirection profile installed
- Target system must be running 10.13 or newer
- TextEdit or another code editing application

# Configuring Preferences

Filevault Reissue allows you to configure specific settings to better brand it for your implementation. The very basics would be:

## Example Mobile Config

```xml
```

## Example Plist

file path: `/Library/Preferences/com.github.cybertunnel.Filevault-Reissue.plist`

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>viewTitle</key>
        <string>Acme Corporation</string>
        <key>viewInstructions</key>
        <string>The Filevault Recovery Key that is stored in the management solution is not valid and may lead to data loss. The recovery key is used to unlock your device in the event of a lost or forgotten password.</string>
        <key>viewLogoPath</key>
        <string>/Library/Application Support/Acme/logos/example.png</string>
        <key>suppressRecoveryKey</key>
        <false />
        <key>usernamePlaceholder</key>
        <string>Username</string>
        <key>passwordPlaceholder</key>
        <string>Passw0rd</string>
        <key>moreInformationText</key>
        <string>Please visit the company's internal website for more information around this utility.</string>
</dict>
</plist>
```

# Attempting Silent Reissue

This tool provides a method to reissuing a key silently and then prompt the user for their credentials if it fails. Below is an example of attempting to reissue a recovery key using the username `macadmin` and passwords of `P@$$\/\/0rc|` and `P@sSW0rD`:

`sudo "/Library/Application Support/Acme/Filevault Reissue.app/Contents/MacOS/Filevault Reissue" --admin-passwords="P@\$\$\\/\\/0rc\|","P@sSW0rD"`