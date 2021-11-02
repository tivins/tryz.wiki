The User should have `":DEV:"` or according privilege in `nel.user` table.

Here is the "default" client_commands_privileges.txt: 
<br>https://raw.githubusercontent.com/osgcc/ryzom/master/ryzom/server/data_shard/client_commands_privileges.txt
<br>[[add client commands]]
<br>See also : https://github.com/ryzom/ryzomcore/blob/core4/ryzom/server/src/entities_game_service/admin.cpp

Target:

* `/a` yourself
* `/b` current target
* `/c`

Samples:

```sh
# dump my bag
/a characterInventoryDump bag
    
# add generic mp into my bag
/a createItemInBag system_mp 999 250
    
# add fine amps in my bag
/a createItemInBag icrm2ms 1 250
```