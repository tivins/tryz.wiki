The Player should have ":DEV:" or according privilege in `nel.user` table.

https://raw.githubusercontent.com/osgcc/ryzom/master/ryzom/server/data_shard/client_commands_privileges.txt

Samples:

```sh
# dump my bag
/a characterInventoryDump bag
    
# add generic mp into my bag
/a createItemInBag system_mp 999 250
    
# add fine amps in my bag
/a createItemInBag icrm2ms 1 250
```