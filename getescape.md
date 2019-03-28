# getescape

### Name

getescape - attempts to find a way to escape a chroot

### Synopsis

```
getescape
```

### Description

getescape attempts to find a way to escape a chroot by traversing a poorly configured /proc/.

getescape writes the findings to stdout, writes nothing if no way was found.

### Example

Run the function. There are no command line arguments.
```
$ getescape
```

### Files

Lists the /proc/PROCESS-ID/root entries.
