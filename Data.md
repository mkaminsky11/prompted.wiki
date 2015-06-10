The purpose of a Linux terminal is to navigate a file tree. Although you can't create files in the same sense as a Linux machine, prompted gives you the ability to simulate a basic file structure.

Files are objects with this structure
```javascript
{
   path: "/path/to/item", //String, required
   folder: false          //boolean, required
   contents: "foo bar"    //String, required for files
                          //for a folder, "contents" can optionally be an array of other files
}
```

### Loading on initialization
If you already have all the data you want when initializing the terminal, load it as an option.
```javascript
var terminal = new prompted(document.getElementById("main"),{
   data: [
     { //just a regular file
       path: "index.html",
       folder: false,
       contents: "<h2></h2>"
     },
     { //empty folder
       path: "foo",
       folder: true
     },
     { //folder with contents
       path: "bar",
       folder: true,
       contents: [
         { //file within folder
           path: "baz",
           folder: false,
           contents: "hi" 
         }
       ]
     },
     { //path specified
       path: "bar/wat.html",
       folder: false,
       contents: ""
     }
   ]
});
```
> NOTE:
> DO **NOT** MANUALLY EDIT `prompted.data`. USE THE FUNCTIONS SPECIFIED BELOW

### prompted.readTree(tree, path)
If you want to load into a path after the `prompted` element has been created, use this. If you want to load it into `/`, use `""` for `path`. If you want to load it into, for example, `~/foo/bar`, use `"~/foo/bar"`.

```javascript
prompted.readTree([
    {
        file: true,
        path: "index.html",
        contents: "foo bar"
    }
], "/");
```

### prompted.REMOVE(path)
Remove the give file(s).
```javascript
prompted.REMOVE("index.html");
prompted.REMOVE("*.js");
prompted.REMOVE("test.css style.css");
```
Returns the deleted files.

## prompted.CREATE(path, folder[, contents])
Creates files or folders. Contents can be specified.
```javascript
prompted.CREATE("/foo", true, {});
prompted.CREATE("index.html", false);
```
Returns the created files.

### prompted.FIND(path);
Returns matching files.
```javascript
prompted.FIND("*.html");
```

### prompted.WRITE(path, contents)
Writes to **FILES ONLY**.
```javascript
prompted.WRITE("*.html", "<h1>hi</h1>");
```
Returns the written files.

### prompted.READ(path)
Returns the contents of matching **FILES** as an array.
```javascript
prompted.READ("*.html")
```

### prompted.exists(path)
Returns `true` if a file exists that matches the input.
```javascript
prompted.exists("*.html");
```