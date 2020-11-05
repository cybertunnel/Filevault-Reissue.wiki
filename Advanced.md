This section outlines some of the more advanced features of Filevault Reissue.

# Silent Reissue Attempt

If you have a company or school wide local administrator on all devices, you can use the silent reissue feature with Filevault Reissue. The example below attempts to reissue the recovery key using `macadmin` with the passwords `P@ssword` and `C@ng3Me!`.

` `

## Security Note

It should be noted that using this method would allow people to use `ps -ax` to possibly see the application running with the specified username and passwords. This would only affect environments where the end user is an administrator.