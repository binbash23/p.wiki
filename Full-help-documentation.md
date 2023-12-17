! - Synopsis: ! <COMMAND> - Description: Execute COMMAND in native shell. It is also possible to execute the command without the space before the slash like '!dir' for example.

'#' - Synopsis: # - Description: Lock pshell console.

/ - Synopsis: / <SEARCHSTRING> - Description: / is an alias to the search command. For more info see the help for the search command. It is also possible to search like this: '/SEARCHSTRING' (without the space after the slash).

0 - Synopsis: 0 - Description: Alias. This alias can be set with the alias command.

1 - Synopsis: 1 - Description: Alias. This alias can be set with the alias command.

10 - Synopsis: 10 - Description: Alias. This alias can be set with the alias command.

2 - Synopsis: 2 - Description: Alias. This alias can be set with the alias command.

3 - Synopsis: 3 - Description: Alias. This alias can be set with the alias command.

4 - Synopsis: 4 - Description: Alias. This alias can be set with the alias command.

5 - Synopsis: 5 - Description: Alias. This alias can be set with the alias command.

6 - Synopsis: 6 - Description: Alias. This alias can be set with the alias command.

7 - Synopsis: 7 - Description: Alias. This alias can be set with the alias command.

8 - Synopsis: 8 - Description: Alias. This alias can be set with the alias command.

9 - Synopsis: 9 - Description: Alias. This alias can be set with the alias command.

add - Synopsis: add - Description: Add a new account.

alias - Synopsis: alias [0-9 [<COMMAND>]] - Description: Show or set an alias. An alias is like a programmable command. Possible alias names are the numbers from 0 to 9.
To set the command 'sc email' on the alias 1 you have to type: 'alias 1 sc Email'. After that you can run the command by just typing 1.
To see all aliases just type 'alias'. If you want to see the command programmed on the alias 3 for example, type 'alias 3'.
To unset an alias, for example the 3, type 'alias 3 -'.

cc - Synopsis: cc - Description: Clear clipboard. Remove anything from clipboard.

changedropboxdbpassword - Synopsis: changedropboxdbpassword - Description: Change password of the dropbox database.
The database will be downloaded from the dropbox account and you can enter a new password. After re-encrypting the dropbox version of the database, the database will be uploaded again.

changepassword - Synopsis: changepassword - Description: Change the master password of current database.
This can take some minutes if there are a lot accounts in it.
Not only the accounts will be re-encrypted but also account history, aliases, command history and so on.

changewebdavdbpassword - Synopsis: changewebdavdbpassword - Description: Change password of the webdav database.
The database will be downloaded from the dropbox account and you can enter a new password. After re-encrypting the dropbox version of the database, the database will be uploaded again. If no UUID for the webdav target is given, the eventually configured default webdav UUID from the configuration table will be taken.

clear - Synopsis: clear - Description: Clear console. The screen will be blanked.

clearhistory - Synopsis: clearhistory - Description: Clear command history.

copypassword - Synopsis: copypassword <UUID> - Description: Copy password from UUID to the clipboard.

countorphanedaccounthistoryentries - Synopsis: countorphanedaccounthistoryentries  - Description: Count orphaned account history entries.

cplast - Synopsis: cplast - Description: Copy password from the latest found account to the clipboard.

delete - Synopsis: delete <UUID>|<SEARCHSTRING> - Description: Delete account with UUID. You can also invalidate the account instead of deleting it. If you do not no the UUID, use a SEARCHSTRING and you will be offered possible accounts to delete.

deletedropboxdatabase - Synopsis: deletedropboxdatabase - Description: Delete dropbox database file in the configured dropbox account.

deleteorphanedaccounthistoryentries - Synopsis: deleteorphanedaccounthistoryentries  - Description: Delete orphaned account history entries.

deletewebdavdatabase - Synopsis: deletewebdavdatabase [<UUID>] - Description: Delete database file in the webdav  remote folder with the same name as the database that is currently opened. If no UUID is given, the configuration table will be searched for the default webdav account.

edit - Synopsis: edit <SEARCHSTRING>> - Description: Edit account. If <SEARCHSTRING> matched multiple accounts, you can choose one of a list.

exit - Synopsis: exit - Description: Quit pshell.

forgetaccounthistory - Synopsis: forgetaccounthistory - Description: Delete all older/archived versions of accounts.

forgetdeletedaccounts - Synopsis: forgetdeletedaccounts - Description: Delete all entries in deleted_accounts table. This table is used and merged between databases to spread the information about which account with which UUID has been deleted. Emptying this table removes any traces of account UUID's which have existed in this database.
You should empty this table on all databases. Otherwise the table will be filled again after the next merge with a database which has entries in the deleted_accounts table.

generatenewdatabaseuuid - Synopsis: generatenewdatabaseuuid - Description: Generate a new UUID for the current database. This is useful if you have copied the database file and want to use it as a new instance. You might also set a new database name. This is just for identifying the different database files.

help - Synopsis: help [COMMAND] - Description: Show help for all pshell commands or show the specific help description for COMMAND.

helpverbose - Synopsis: helpverbose - Description: Show help for all pshell commands in one line.

history - Synopsis: history - Description: Show history of all user inputs in the the pshell.

idletime - Synopsis: idletime - Description: Show idletime in seconds after last command.

invalidate - Synopsis: invalidate <UUID>|<SEARCHSTRING> - Description: Invalidate account with UUID or SEARCHSTRING. If you do not know the UUID, just enter a searchstring and you will be offered possible accounts to invalidate.
If you invalidate an account the account will be invisible in normal operation. If you search something, invalidated accounts are not visible unless you change the settings (see command 'help showinvalidated').

list - Synopsis: list - Description: List all accounts ordered by the last change date.

listdropboxfiles - Synopsis: listdropboxfiles - Description: List all files in configured dropbox folder.

listinvalidated - Synopsis: listinvalidated - Description: List all invalidated accounts.

listsshfiles - Synopsis: listsshfiles [UUID] - Description: List all files in ssh folder.

listwebdavfiles - Synopsis: listwebdavfiles [UUID] - Description: List all files from the webdav account with UUID. If no is given, the default webdav UUID from the configuration table will be taken if exists.

lock - Synopsis: lock - Description: Lock pshell console. You will need to enter the password to unlock the pshell again

maxhistorysize - Synopsis: maxhistorysize [MAX_SIZE] - Description: Show current max history size or set it. This limits the amount of history entries that will be saved in the shell_history table in the database.
To disable the pshell history, set this value to 0.

merge2dropbox - Synopsis: merge2dropbox - Description: Merge local database with dropbox database copy.

merge2file - Synopsis: merge2file [<FILENAME>] - Description: Merge local database with another database identified by FILENAME. If FILENAME is not given, the configuration table will be searched for a default merget target file. This can be set with: setdefaultmergetargetfile.

merge2ssh - Synopsis: merge2ssh [<UUID>] - Description: Merge local database with a ssh target which has to be accessible with the account UUID.
If UUID is not given, the configuration table will be searched for a default ssh account UUID and, if one is found, it will be used to connect to the ssh target. You can use the command 'setsshaccountuuid' to set the default ssh account UUID.

merge2webdav - Synopsis: merge2webdav [<UUID>] - Description: Merge local database with a webdav target which has to be accessible with the account UUID.
If UUID is not given, the configuration table will be searched for a default webdav account UUID and, if one is found, it will be used to connect to the webdav target. You can use the command 'setwebdavaccountuuid' to set the default webdav account UUID.

opendatabase - Synopsis: opendatabase <DATABASE_FILENAME> - Description: Try to open a p database file with the name DATABASE_FILENAME. If the database does not exist, a new one with the filename will be created.
With this command you can switch between multiple p databases.

quit - Synopsis: quit - Description: Quit pshell.

redo - Synopsis: redo [<HISTORY_INDEX>|?] - Description: Redo the last shell command. The redo command itself will not appear in the command history. You can choose the index of the command in your history if you want.
If you choose no index, the latest command will be executed.
If you use redo ? you will see the current command history with the indices to choose from.

revalidate - Synopsis: revalidate <UUID>|<SEARCHSTRING> - Description: Revalidate account with UUID or use SEARCHSTRING to find the account you want to revalidate.

sc - Synopsis: sc <SEARCHSTRING> - Description: Search for SEARCHSTRING in all accounts. If one or more account(s) match the SEARCHSTRING, the password of the first account will be copied to the clipboard.
Note: Linux users need to install pyperclip3 and xclip to use the copy/paste feature!

sca - Synopsis: sca <SEARCHSTRING> - Description: Search for SEARCHSTRING in all accounts. If one or more account(s) match the SEARCHSTRING, the URL, loginname and password of the first account will be copied to the clipboard one after another. 
Note: Linux users need to install pyperclip3 and xclip to use the copy/paste feature!

scl - Synopsis: scl <SEARCHSTRING> - Description: Search for SEARCHSTRING in all accounts. If one or more account(s) match the SEARCHSTRING, the loginname of the first account will be copied to the clipboard.
Note: Linux users need to install pyperclip3 and xclip to use the copy/paste feature!

scu - Synopsis: scu <SEARCHSTRING> - Description: Search for SEARCHSTRING in all accounts. If one or more account(s) match the SEARCHSTRING, the URL of the first account will be copied to the clipboard.
Note: Linux users need to install pyperclip3 and xclip to use the copy/paste feature!

search - Synopsis: search <SEARCHSTRING> - Description: Search for SEARCHSTRING in all account columns.

searchhelp - Synopsis: searchhelp <SEARCHSTRING> - Description: Search for all commands that contain SEARCHSTRING.

searchhelpverbose - Synopsis: searchhelpverbose <SEARCHSTRING> - Description: Search for SEARCHSTRING in all help texts.

searchinvalidated - Synopsis: searchinvalidated <SEARCHSTRING> - Description: Search for SEARCHSTRING in all columns of invalidated accounts.

setdatabasename - Synopsis: setdatabasename <NAME> - Description: Set database to NAME. This is a logical name for the current database. To unset the database name, set it to '-'

setdefaultmergetargetfile - Synopsis: setdefaultmergetargetfile <UUID> - Description: Set a default merge target file in the configuration tableThis filename will be used when merge2file is called without a target filename.

setdropboxapplicationuuid - Synopsis: setdropboxapplicationuuid <UUID> - Description: Set the dropbox application account uuid in configuration.

setdropboxtokenuuid - Synopsis: setdropboxtokenuuid <UUID> - Description: Set the dropbox token account uuid in configuration.

setsshaccountuuid - Synopsis: setsshaccountuuid <UUID> - Description: Set a default account in the configuration table to connect to a ssh target.This account will be used if the command merge2ssh is called without an account UUID.

setwebdavaccountuuid - Synopsis: setwebdavaccountuuid <UUID> - Description: Set a default account in the configuration table to connect to a webdav target.This account will be used if the command merge2webdav is called without an account UUID.

shadowpasswords - Synopsis: shadowpasswords [on|off] - Description: Set shadow passwords to on or off in console output or show current shadow status.
This is useful if you are not alone watching the output of this program on the monitor.

showaccounthistory - Synopsis: showaccounthistory <UUID>|<SEARCHSTRING> - Description: Show change history of account with UUID. If you do not know the uuid, use a SEARCHSTRING and you can choose from possible existing accounts which include your SEARCHSTRING.

showconfig - Synopsis: showconfig - Description: Show current configuration of the environment including if account passwords are shadowed, if verbose mode is ...

showinvalidated - Synopsis: showinvalidated [on|off] - Description: Show invalidated accounts. If empty the current status will be shown.

showlinks - Synopsis: showlinks - Description: Show links to github homepage, binary downloads etc.

showstatusonstartup - Synopsis: showstatusonstartup [on|off] - Description: Show status when pshell starts.

showunmergedwarning - Synopsis: showunmergedwarning [on|off] - Description: Show warning on startup if there are unmerged changes in local database compared to the latest known merge database.
With no arguments, the current status will be shown.

slowprintenabled - Synopsis: slowprintenabled [on|off] - Description: Enable, disable or show the status of the slow printing feature. The slow printing feature prints lots of queries a bit slower, which looks kinda cool :) But if you think it's anoying, disable it (created for ben).

sp - Synopsis: sp <UUID>|<SEARCHSTRING> - Description: Set password for account with UUID or SEARCHSTRING. If shadow passwords is on, the password will be read hidden so that none can gather it from your screen. If you do not no the UUID, use a SEARCHSTRING and you will be offered possible accounts the change the password for.

sql - Synopsis: sql <COMMAND> - Description: Execute COMMAND in database in native SQL language. The p database is fully accessable with sql commands.

st - Synopsis: st <SEARCHSTRING> - Description: Search for SEARCHSTRING in the type field of all accounts

status - Synopsis: status - Description: Show configuration and database status.
A short overview of the database will be shown including number of accounts, encryption status, database name...

timeout - Synopsis: timeout [<MINUTES>] - Description: Set the maximum pshell inactivity timeout to MINUTES before locking the pshell (0 = disable timeout). Without MINUTES the current timeout is shown.

trackaccounthistory - Synopsis: trackaccounthistory on|off - Description: Track the history of changed accounts. You may also want to use the command: 'forgetaccounthistory' to delete all archived accounts.

updatep - Synopsis: updatep - Description: Update p. Depending on your operating system, the latest p binary will be downloaded from git and saved in the current folder with the ending '_latest'.
For windows this will be: p.exe_latest
For linux this will be: p_latest
You have to stop p after that and delete the old p binary and replace it with the new downloaded one.

verbose - Synopsis: verbose on|off - Description: Show verbose account infos true or false.
If verbose is on then creation, change and invalidation timestamps will be shown.

version - Synopsis: version - Description: Show program version info.
