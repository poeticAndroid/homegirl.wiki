System functions.

**`sys.stepinterval([milliseconds]): milliseconds`**  
Get/set the minimum amount of time between each stepping of the program. By default this is set to `-1`, which means that the program will only be stepped whenever there is new input.

**`sys.listenv(): keys[]`**  
Get a list of all environment variables on the system.

**`sys.env(key[, value]): value`**  
Get/set a given environment variable on the system.

**`sys.time(): hour, minute, second, UTCoffset`**  
Get the current local time.

**`sys.date(): year, month, date, weekday`**  
Get the current local date.

**`sys.exit([code])`**  
End the program with given exitcode when this step is done. This will call the `_shutdown` function with the given exitcode.

**`sys.permissions(drive[, perms]): perms`**  
Get/set permissions for a given drive.

**`sys.requestedpermissions(drive[, perms]): perms`**  
Get/set requested permissions for a given drive.

**`sys.exec(filename[, args[][, cwd]]): success`**  
Load and run given program independently of this program.

Child programs
--------------
**`sys.startchild(filename[, args[]]): child`**  
Load and run given program as a child and return it.

**`sys.childrunning(child): bool`**  
Return `true` if given child is still running.

**`sys.childexitcode(child): int`**  
Return exitcode of given child.

**`sys.writetochild(child, str)`**  
Send given str to given child's default input.

**`sys.readfromchild(child): str`**  
Read from given child's default output.

**`sys.errorfromchild(child): str`**  
Read from given child's error output.

**`sys.killchild(child)`**  
Force child to end itself.

**`sys.forgetchild(child)`**  
Forget about that child.
