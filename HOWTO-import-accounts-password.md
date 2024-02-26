If you have already some accounts then you can create a csv file with them and import it into p.

First create a csv file with content like this:
```
"UUID";"Name";"URL";"Loginname";"Password";"Type";"Connectortype"
"";"test";"dsaf";" fd";"dsf adadsf ads f";"Web";"ssh"
"";"test2";"url";"loggo";"";"Web";""
```
The first line is the header line.

The following lines contain the accounts to be imported.

Use the " for quoting and the ; as the seperator.

To escape the " use 2 of them: "". For example to insert a password that contains a " like:
```
hallo"hallo
```
You would have to insert a line like this:

```
"";"name";"url";"login";"hallo""hallo";"Web";""
```
