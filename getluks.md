# getluks

### Name

getluks 

### Synopsis

```
getluks - attempt to detect disk crypto with lsblk or dmesg"
```

### Description

getluks uses lsblk to look for partitions of type crypt, indicating disk crypto. If lsblk is not available getluks uses dmesg to search a crypt partition.

getluks writes the report to stdout.

### Example

Run the function. There are no command line arguments.
```
$ getluks
```
