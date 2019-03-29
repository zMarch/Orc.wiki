## srm

### Name

srm - a wrapper around shred

### Synopsis

```
srm FILE
```

### Description

srm is just a wrapper around shred, basically. File overwrite, truncate and remove is configrued in the wrapper function.

The argument is
- *FILE*:
The file to overwrite, truncate and remove.

### Restriction

On modern file systems the overwriting of a file does not ensure the overwriting on the disk. Data of the removed file could stay on the disk despite the overwriting attempt.

### Examples

Removes the file myfile.
```
$ srm myfile
```