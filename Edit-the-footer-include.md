In `_layout.ejs`, these lines are responsible for pulling in other `.ejs` files as includes. This syntax:

`<%- partial("/html/partials/_footer") %>`

pulls in the partial at:

`src/html/partials/_footer.ejs`

* Edit the copyright date in this partial to make it current, and recompile (`harp compile ./src ./dist`). See the current year appearing in the footer of both `dist/index.html` and `dist/page2.html` when you refresh your browser.