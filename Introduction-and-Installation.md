**Note:** installation of Harp and the exercises that follow should take no more than 20 minutes if everything is working smoothly. If you get stuck, please reach out immediately!

We'd like to use pre-compiled CSS like Sass and use includes the way we would in a powerful CMS site -- but we don't want to use a CMS at all. A static site generator like Harp fits the bill. Harp.js uses Node.js in the background to do its thing -- we'll be writing hardly any command-line JS ourselves. It can then compile our Sass and template partials in our `src` directory to vanilla HTML and CSS in our `dist` directory, or it can spin up a temporary Harp server right on your local machine for an easier development workflow. 

To install Node.js and then Harp, follow the instructions at their site here:

http://harpjs.com/docs/environment/install

If you're unsure whether you already have Node installed, open a command line on your Mac using **Terminal** and enter:

`node --version`

Which should result in a message similar to: 

`v0.10.31`

When you have Harp installed, you should also be able to:

`harp --version`

And see a similar message. Then we're ready to set up this sample project on your local machine.