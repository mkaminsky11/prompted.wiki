This page documents all of the commands which can be input. For example
```shell
root@localhost# echo "hello"
```
has the command `echo`, which is evaluated using `prompted.echo(val)`. Unless the command is located in the array `prompted.rawCommands`, the input is cleaned of the command itself and any tags.
```
rm -rf foo ---cleaned to---> foo
```

### help
Lists all of the available commands in the array `prompted.commands`. Can also be called using `prompted.help(val)`, where the value of `val` doesn't matter.

```javascript
prompted.help("whatever");
```

### history
Lists the previous commands, stored in the array `prompted.commandHistory`. Can also be called using `prompted.history(val)`, where the value of `val` doesn't matter.

```javascript
prompted.history("whatever");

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
### touch
Creates the specified files.
```shell
$ touch index.html
$ touch */index.js
$ touch foo bar baz
```
Can also be called using `prompted.touch(val)`, like:
```javascript
prompted.touch("foo bar baz");
```

### mkdir
Creates the specified folder.
```shell
$ touch test
$ touch */lib
$ touch foo bar baz
```
Can also be called using `prompted.mkdir(val)`, like:
```javascript
prompted.mkdir("foo bar baz");
```

### pwd
Outputs `prompted.path`, the current working directory. Can also be called using 
`prompted.pwd(val)`, where the value of `val` doesn't matter.

```javascript
prompted.pwd("whatever");
```

### clear
Clears the terminal. Can also be called using `prompted.clear(val)`, where the value of `val` doesn't matter.

```javascript
prompted.clear("whatever");
```

### cat
Outputs the contents of files that match the input.
```shell
$ cat *.html
$ cat test.js
```
Can also be used like `prompted.cat(val)`.
```javascript
prompted.cat("index.html");
prompted.cat("index.html test.html");
```

### ls
Lists all of the files in the matching folder.
```shell
$ ls
$ ls foo
$ ls *
```
Can also be used with `prompted.ls(val)`.
```javascript
prompted.ls("");
prompted.ls("*");
```

### cd
Changes the working directory.
```shell
$ cd /foo
$ cd /
```
Can also be used with `prompted.cd(val)`.
```javascript
prompted.cd("/");
```