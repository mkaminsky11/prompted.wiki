# Basics

## Loading the files
First CSS
```html
<link rel="stylesheet" href="prompted/css/prompted.css">
<link rel="stylesheet" href="prompted/css/prompted-default.css">
```
Then JavaScript
```html
<script src="prompted/js/prompted.js"></script>
```

## Creating the element(s)
Make something to hold the terminal
```html
<div id="main" style="position: absolute;top: 0;left: 0;width: 100%;height: 100%;">
</div>
```

## Initialize!
`prompted` will return an array of `_prompted` elements, even if you only pass one element as an argument.
```javascript
//most basic initialization
var terminal = prompted(document.getElementById("main"),{})[0];
```
You can pass any single or array of dom elements, as well as [options](Options).

##Read More
+ [Options](Options)
+ [Data](Data)