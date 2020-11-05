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

```xml
```

# Attempting Silent Reissue

This tool provides a method to reissuing a key silently and then prompt the user for their credentials if it fails. Below is an example of attempting to reissue a recovery key using the username `macadmin` and passwords of `P@$$\/\/0rc|` and `P@sSW0rD`:

`sudo "/Library/Application Support/Acme/Filevault Reissue.app/Contents/MacOS/Filevault Reissue" --admin-passwords="P@\$\$\\/\\/0rc\|","P@sSW0rD"`