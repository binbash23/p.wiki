It is possible to export and import your accounts. 

The easiest way is to use the [importcsv](https://github.com/binbash23/p/wiki/Full-help-documentation#importcsv) and [export2csv](https://github.com/binbash23/p/wiki/Full-help-documentation#export2csv) pshell commands.

```
[p.db] pshell> help export

COMMAND

 export2csv

SYNOPSIS

 export2csv [<SEARCHSTRING>]

DESCRIPTION

 Export accounts to an unencrypted csv file. If you add a <SEARCHSTRING> you
 can restrict the accounts to export to accounts that match this string.
```


```
[p.db] pshell> export
WARNING: You are going to export accounts to an unencrypted csv file!!!
Are you really sure you want to do this?
Enter "yes" to continue: yes
Please enter master password: 
1 account(s) exported to file: /home/peter/p/export.csv
[p.db] pshell> 
```

Now you can use the unencrypted csv file as you need. Maybe you want to import a lot of accounts then you can use the export csv file as a template and add your account line after line into it and then import them all together into the encrypted p database:

```

```