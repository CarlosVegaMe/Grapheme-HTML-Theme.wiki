
# Graphemic-Color Synaesthesia

> The Grapheme Theme was inspired from Marc-Jacques Mächler article titled: Synaesthesia and Learning A Differentiated View of Synaesthetic Perceptional Awareness.

## Design

Through out each page, everything within the .c div class will be automatically styled with the [jquery highlight plugin.](http://bartaz.github.io/sandbox.js/jquery.highlight.html) The highlight plugin searches text of given elements, in this case
```html
<c>this code is searched</c>
```

The jQuery function applies class to each letter and each letter style. On-load, the output looks like this: 

```html
<c> <span class="blue">t</span> <span class="green"> </span> <span class="pink">i</span> <span class="purple>s</span></c>
```

## Structure
The image below is shows the html format used without file links. Include the file links to ensure functionality.
The style sheet corresponds with the class and style to the elements.

```css
.blue	{ background-color: #0000FF;}
.green	{ background-color: #008000;}
.purple	{ background-color: #800080;}
.yellow	{ background-color: #FFFF00;}
.pink	{ background-color: #FF00FF;}
```
## Edit
Editing the colors or adding functions (symbols, different alphabet) can be done with editing the core files.

### Editing: Style Sheet
The class of the stylesheet file is titled `fontcolor-theme.css` and it can be found here:

     Grapheme Theme/files/css/fontcolor-theme.css

With this stylesheet you may modify the color of the individual letters and numbers by editing the font color theme. Open the file with your favorite ![Text Editor](http://lifehacker.com/5706475/five-best-text-editors">text editor). As example, if I want to change every letter `a` then you will want to change the Hex color of the style class.

## Editing: Functions

The functions of the jQuery plugin file is titled `fontcolor.js` and it can be found here: 
     Grapheme Theme/files/js/fontcolor.js
With the fontcolor.js you may add characters, change the characters. Just remember, if you add any new characters, remember to add them in the style sheet. The image below is an example of the jQuery file. 









# (GitHub-Flavored) Markdown Editor

Basic useful feature list:

 * Ctrl+S / Cmd+S to save the file
 * Ctrl+Shift+S / Cmd+Shift+S to choose to save as Markdown or HTML
 * Drag and drop a file into here to load it
 * File contents are saved in the URL so you can share files


I'm no good at writing sample / filler text, so go write something yourself.

Look, a list!

 * foo
 * bar
 * baz

And here's some code! :+1:

```javascript
$(function(){
  $('div').html('I am a div.');
});
```

This is [on GitHub](https://github.com/jbt/markdown-editor) so let me know if I've b0rked it somewhere.


Props to Mr. Doob and his [code editor](http://mrdoob.com/projects/code-editor/), from which
the inspiration to this, and some handy implementation hints, came.

### Stuff used to make this:

 * [markdown-it](https://github.com/markdown-it/markdown-it) for Markdown parsing
 * [CodeMirror](http://codemirror.net/) for the awesome syntax-highlighted editor
 * [highlight.js](http://softwaremaniacs.org/soft/highlight/en/) for syntax highlighting in output code blocks
 * [js-deflate](https://github.com/dankogai/js-deflate) for gzipping of data to make it fit in URLs


