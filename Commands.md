This page documents all of the commands which can be input. For example
```shell
root@localhost# echo "hello"
```
has the command `echo`, which is evaluated using `prompted.echo(val)`. Unless the command is located in the array `prompted.rawCommands`, the input is cleaned of the command itself and any tags.
```
rm -rf */ ---cleaned to---> */
```

### help
Lists all of the available commands in the array `prompted.commands`. Can also be called using `prompted.help(val)`, where the value of `val` doesn't matter.

### history
Lists the previous commands, stored in the array `prompted.commandHistory`. Can also be called using `prompted.history(val)`, where the value of `val` doesn't matter.

### rm
Removes the specified files and folders.
```shell
$ rm index.html
$ rm *.js
$ rm foo bar baz #will delete foo, bar, and baz
```
Can also be called using `prompted.rm(val)`, like:
```javascript
prompted.rm("foo bar baz");
```
