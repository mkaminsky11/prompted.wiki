When you first use the `prompted` command, you can pass an object of options with it.
```javascript
var terminal = prompted(document.getElementById("main"),{
  //options go here
})[0];
```

All of the following can be modified by using, for example:
```javascript
terminal.prompt = "zsh>";
```

### prompt
This is the prompt at the beginning of each input line. For example, in
```shell
$ rm -rf /
```
`$` is the prompt. By default, it is `root@localhost`. You know, for fun.

### path
This is the initial working directory. By default, it is `/`.

### beforeInput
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

### afterInput
This is exactly like [beforeInput](#beforeInput), but is called after the input is evaluated.

### disable
This is a boolean, which, if set to `true`, will prevent the input from being evaluated. [beforeInput](#beforeInput) and [afterInput](#afterInput) will still be called, however. Defaults to `false`.

### introText
This is displayed when the terminal initializes. It can have HTML. Defaults to
```
 ________  ________  ________  _____ ______   ________  _________  _______   ________
|\   __  \|\   __  \|\   __  \|\   _ \  _   \|\   __  \|\___   ___\\  ___ \ |\   ___ \
\ \  \|\  \ \  \|\  \ \  \|\  \ \  \\\__\ \  \ \  \|\  \|___ \  \_\ \   __/|\ \  \_|\ \
 \ \   ____\ \   _  _\ \  \\\  \ \  \\|__| \  \ \   ____\   \ \  \ \ \  \_|/_\ \  \ \\ \
  \ \  \___|\ \  \\  \\ \  \\\  \ \  \    \ \  \ \  \___|    \ \  \ \ \  \_|\ \ \  \_\\ \
   \ \__\    \ \__\\ _\\ \_______\ \__\    \ \__\ \__\        \ \__\ \ \_______\ \_______\
    \|__|     \|__|\|__|\|_______|\|__|     \|__|\|__|         \|__|  \|_______|\|_______|
A Linux terminal emulator written in Javascript.
Support the project by starring us <a href='https://github.com/mkaminsky11/prompted'>here</a>
Type "help" to see all of the available commands
```

### disabledCommands
A list of commands that are disabled. duh. Defaults to `[]`.

## theme
The theme of the editor. Defaults to `default`. For more information, see the section on [Themes](Themes)

***

## Read More
+ [Data](Data)
+ [Commands](Commands)