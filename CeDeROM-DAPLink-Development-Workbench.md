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

### CHKDSK win10

CHKDSK on win10 causes test to fail. It marks fs as dirty. Disabling `test_fs()` allows test to follow. Probably will have to check `VFS` implementation and fix to support CHKDISK/FSCK operations..

## DONE

### UART/CDC problem on K64F

Probably hardware failure / bug. Replacing board fixed malformed `{init}` packet problem.