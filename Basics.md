### Loading the files
First CSS
```html
<link rel="stylesheet" href="prompted/css/prompted.css">
<link rel="stylesheet" href="prompted/css/prompted-default.css">
```
Then JavaScript
```html
<script src="prompted/js/prompted.js"></script>
```

### Creating the element
Make something to hold the terminal
```html
<div id="main" style="position: absolute;top: 0;left: 0;width: 100%;height: 100%;">
</div>
```

### Initialize!
```javascript
//most basic initialization
var terminal = prompted(document.getElementById("main"));
```
It is required that you pass a single dom element, and you can also pass [options](Options) like this:
```javascript
var terminal = prompted(document.getElementById("main"),{
  //options go here
});
```

***

### Read More
+ [Options](Options)
+ [Data](Data)