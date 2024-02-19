When you get this error after an update:
```
Error writing merge history entry to database: table merge_history has no column named return_code
```
you have to create the missing column in the table merge_history:
```
sql alter table merge_history add column return_code text
```