Harp can look at .json files to easily pull in data and generate HTML. This is similar to Angular's `ng-repeat` that iterates over a JS array or object to populate a table with rows and cells.

A simple example of this is located in `src/html/partials/_header.ejs`, which is looking at the object in `_data.json` to create the nav links in our main navigation.

* Edit the JSON object in `_data.json` to add a new link called "Privacy Policy" to the navigation. Recompile (`harp compile ./src ./dist`) to see the new link on both `index.html` and `page2.html` in your browser.

Read more about how Harp handles metadata here: http://harpjs.com/docs/development/metadata