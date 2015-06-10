When you first use the `prompted` command, you can pass an object of options with it.
```javascript
var terminal = prompted(document.getElementById("main"),{
  //options go here
});
```

All of the following can be modified by using, for example:
```javascript
terminal.prompt = "zsh>";
```

### prompted.prompt
This is the prompt at the beginning of each input line. For example, in
```shell
$ rm -rf /
```
`$` is the prompt. By default, it is `root@localhost`. You know, for fun.

### prompted.path
This is the initial working directory. By default, it is `/`.

### prompted.beforeInput
This is a function which accepts 1 parameter: the value of the input. This function is called before the function is actually executed.
```javascript
...
{
   beforeInput: function(val){
      alert("something input");
   }
}
...
```

### prompted.afterInput
This is exactly like [beforeInput](#beforeInput), but is called after the input is evaluated.

### prompted.disable
This is a boolean, which, if set to `true`, will prevent the input from being evaluated. [beforeInput](#beforeInput) and [afterInput](#afterInput) will still be called, however. Defaults to `false`.

### prompted.introText
This is displayed when the terminal initializes. It can have HTML. Defaults to
```
<h2 style="margin:0">PROMPTED</h2>

A Linux terminal emulator written in Javascript.
Support the project by starring us <a href='https://github.com/mkaminsky11/prompted'>here</a>

Type "help" to see all of the available commands
```

### prompted.disabledCommands
A list of commands that are disabled. duh. Defaults to `[]`.

### prompted.theme
The theme of the editor. Defaults to `default`. For more information, see the section on [Themes](Themes)

***

### Read More
+ [Data](Data)
+ [Commands](Commands)