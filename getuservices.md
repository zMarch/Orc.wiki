## getuservices

### Name

getuservices - list all running services with non-user accounts in passwd

### Synopsis

```
getuservices
```

### Description

getuservices lists all processes which are not associated to a user with a valid login shell. The users with login shell could be listed with the getusers command.

Typical getuservices lists processes like web-server or database-server.

getuservices lists the processes to stdout.

### Example

Run the function. There are no command line arguments.
```
$ getuservices
```
