This page documents all of the commands which can be input. For example
```shell
root@localhost# echo "hello"
```
has the command `echo`, which is evaluated using `prompted.echo(val)`. Unless the command is located in the array `prompted.rawCommands`, the input is cleaned of the command itself and any tags.
```
rm -rf */ ---cleaned to---> */
```

## prompted.help(val)
Lists all of the available commands in the array `prompted.commands`

## prompted.history(val)
Lists the previous commands, stored in the array `prompted.commandHistory`

## mv
