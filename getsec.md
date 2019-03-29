# getsec

### Name

getsec - checks for the presence of SELinux, AppArmor, and GrSec.

### Synopsis

```
getsec
```

### Description

getsec checks for the presence of SELinux, AppArmor, and GrSec.

getsec writes the report to stdout.

### Example

Run the function. There are no command line arguments.
```
$ getsec
```

### Development

I thought about adding stuff for rkhunter/chkrootkit, but in my experience they're not much of a threat unless you're using rootkits from 2003.