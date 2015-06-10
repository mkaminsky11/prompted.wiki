If you want to create a custom function, you have to decide if it is "raw" or not. A "raw" command will have the raw input passed, tags and all. A non-raw command will have the tags parsed out.

```
$ rm -rf test.html

raw: test.html
not raw: -rf test.html
```
### prompted.createCommand(command_name, callback, raw)
This will create a new command. For example:
```
prompted.createCommand("wat", function(val){
   prompted.print(val);
}, false);
```
Will create `prompted.wat(val)`.
> **WARNING: This may overwrite another function, so be careful!**

### prompted.disableCommand(command_name)
This will disabled the command. If:
```
prompted.disableCommand("wat");
```
If you input:
```
$ wat test.html
```
Nothing will happen.

### prompted.enableCommand(command_name)
Will re-enable the command.

### prompted.commandDisabled(command_name)
Checks if a command is disabled.