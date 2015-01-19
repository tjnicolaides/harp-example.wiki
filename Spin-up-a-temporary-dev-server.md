Having to recompile in between each change is a bottleneck for fast development. Luckily, Harp comes with a server built in that can watch our `src` directory and display our changes immediately, allowing us to save in our text editor and come right over to refresh our browser without the stop at the command line. (Sorry, no LiveReload yet -- soon!)

Instead of compile, at the root of our project directory we'll use this in the command line:

`harp server ./src`

At which point you should see this:

`------------
Harp v0.14.0 – Chloi Inc. 2012–2014
Your server is listening at http://localhost:9000/
Press Ctl+C to stop the server
------------`

If you navigate to **http://localhost:9000** in your browser, you'll see a view of your project as it currently is written in the `src` directory. Try making changes to your .ejs files now and refresh to see them take effect immediately.

In order for them to arrive in the `dist` directory, you will need to use **Ctrl + C** to stop the server and recompile using `harp compile ./src ./dist` again. 

Check out more about the Harp server here: http://harpjs.com/docs/environment/server
