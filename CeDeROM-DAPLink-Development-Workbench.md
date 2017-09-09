# TODO

* [ ] Documentation
  * [ ] FAQ
  * [ ] HIC Specification
  * [ ] HIC devices description

# BUGS

## TODO

### Wrong remount count

Looks like firmware crash. During firmware upload, device disappears, reapears and upload takes place gaina. Find cause and fix.

Guess:
* `virtual_fs.h / vfs_create_file()` adding new file after read/write -> undefined behavior.
* `virtual_fs.h / vfs_set_file_change_callback()` callback when file is created or attributes changed.


## DONE

### UART/CDC problem on K64F

Probably hardware failure / bug. Replacing board fixed malformed `{init}` packet problem.