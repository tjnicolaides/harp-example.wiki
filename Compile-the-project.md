Once we've had a chance to view what the output of the Harp engine should be, let's remove it and try generating it ourselves. In Finder, drag the `dist` directory to the Trash. Or, from the command line:

`rm -rf ~/Desktop/harp-example/dist`

Now you should be left with just the `src` directory. In the terminal, we should `cd` to the root of our project, which is located at `~/Desktop/harp-example`.

Here, we'll use the command:

`harp compile ./src ./dist`

You should see the `dist` directory reappear along with `index.html`, and a `css` and `js` subdirectory. Open the HTML page in your browser to verify that everything compiled into a valid, styled webpage again.

If you wish, you can read more about compiling with Harp here: http://harpjs.com/docs/environment/compile