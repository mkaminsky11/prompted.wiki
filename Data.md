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