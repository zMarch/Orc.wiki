# wiper

### Name

wiper - removes string from wtmp

### Synopsis

```
wiper TEXT
```

### Description

wiper uses utmpdump to dump wtmp into plaintext and then greps out the string given as an argument. It then repacks the modified file into /var/log/wtmp, and ensures that the file is nicely timestomped.


Argument is
- *TEXT*:
Text to search with grep.


### Examples

```
$ wiper key
```