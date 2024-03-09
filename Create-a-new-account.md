To create a new account in the password database, use the [add](https://github.com/binbash23/p/wiki/Full-help-documentation#add) command:

```
[p.db] pshell> add My new account
Add account
UUID          : d2eef200-94bd-4345-86b3-826bcb376e23
Name          : My new account
URL           : 
...
```

Now you can fill the account attributes:

```
UUID            : 51689195-4977-4c06-a19f-ac70823fbd4a - The UUID is an unique identifier for the account
Name            : user@gmx.de GMX EMail Account        - Choose a name for the new account
URL             : gmx.de                               - If there is an url where the account is located, add it here
Loginname       : user123@gmx.de                       - The login name for the account
Password        : 123secret                            - The password for the account
Type            : Emailaccount                         - Choose a name for the type of this account
Connectortype   :                                      - If this is a connector account, put ssh/dropbox/file or webdav here

```