Themes are used to decorate the terminal. The default theme is `default`, and the style is found in `prompted/css/prompted-default.css`.

When a theme is applied to a prompted terminal, the class `prompted-s-<theme name>` is applied. So, for example, the default is `prompted-s-default`. To style this, `prompted-default.css` has styles like:
```css
.prompted-s-default pre{
  /* styles go here */
}
```

You can create your own themes by loading the CSS file and using `_prompted.setTheme(theme)`.


***
## Read More
+ [Options](Options)
+ [Data](Data)