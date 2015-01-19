Now let's open a file in `src` and make an edit to see the result in our browser. In your favorite text editor, open `src/index.ejs` and `src/_layout.ejs`. 

`.ejs` is a file extension for Embeddable Javascript and may look familiar to some PHP templates you've worked with previously. These files contain our HTML and allow us to specify where some files get compiled into others. 

Files that start with `_` in the filename get ignored by the compiler until they are encountered as layouts or includes. Here, `_layout.ejs` contains the common layout for this project, with the `<doctype>`, `<head>` and `<body>` elements and all the shared components that a multi-page site would have.

Some things to try here:

* Modify the text in `index.ejs` and recompile (`harp compile ./src ./dist`) to see the change in your browser.
* Create `page2.ejs` file in the same directory as `index.ejs` with different content. Recompile and view `dist/page2.html` in a browser to see it has also made use of the `_layout.ejs` file.

Read more about layout and yield in Harp here:
http://harpjs.com/docs/development/layout

http://harpjs.com/docs/development/yield