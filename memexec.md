# memexec

### Name

getsuspect - pulls down my suspect script and runs it

### Synopsis

```
memexec URL
```

### Description

memexec uses some janky perl (see [in-memory-only-elf-execution](https://magisterquis.github.io/2018/03/31/in-memory-only-elf-execution.html) who I stole much of the basis of it for) to execute a binary in-memory.

A proxy could be set in https_proxy shell variable.

Argument is
- *URL*:
The URL to load the program file. A http or https based address.

### Restrictions

No argument passing to the program is supported.

Only x64 is supported.

### Examples

Load and run a program.
```
$ memexec http://www.example.com/programs/mytool
```

Load the program file via proxy.
```
$ http_proxy=http://proxy.example.com:8080
$ memexec http://www.example.com/programs/mytool
```

### See

[in-memory-only-elf-execution](https://magisterquis.github.io/2018/03/31/in-memory-only-elf-execution.html)