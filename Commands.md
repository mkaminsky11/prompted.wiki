This page documents all of the commands which can be input. For example
```shell
root@localhost# echo "hello"
```
has the command `echo`, which is evaluated using `_prompted.echo(val)`. Unless the command is located in the array `__prompted.rawCommands`, the input is cleaned of the command itself and any tags.
```
rm -rf */ ---cleaned to---> */
```