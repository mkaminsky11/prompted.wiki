When you first use the `prompted` command, you can pass an object of options with it.
```javascript
var terminal = prompted(document.getElementById("main"),{
  //options go here
})[0];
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