The goal of this page is to provide a very concise working knowledge of all of the new tools that are required to work with connectoscope/vistorian/networkcube.

Install Node.js from https://nodejs.org/en/

## NPM
Once you have installed Node, NPM is also installed. NPM is a package manager. It makes it easy for Javascript developers to share and reuse code.

To install a package, you would say:

    npm install <packagename>

But actually you would seldom issue precisely this command, unless you are just hacking around in a private project that you weren't going to share with anyone else. 

Generally speaking, you would either install something _globally_, which would make it available on the command line, e.g. typescript

    npm install -g typescript

or, you would install something into a source-controlled project in such a way that it can be tracked, so that other developers and other machines (like the azure web server) can properly install that package as well. 

    npm install --save mongodb

### Obvious questions
**How does that "save to a project" thing work?**
Developer 1 (in command prompt):

    mkdir proj1
    npm init
    npm install --save mongodb
    npm install --save express
    npm install --save cookie-parser
    git commit ...
    git push

Developer 2 (in a command prompt)

    git clone ...
    npm install

Here's what happens. Dev 1 creates a new project and calls `npm init`. This creates a file called _package.json_ . After that, each call to `npm install --save` adds a reference to that project in the _package.json_ and also creates a directory for that package under `node_modules/` . Dev 1 checks in their code, including the _package.json_ file. Dev 2 clones the repo, then calls `npm install`. NPM looks at the _package.json_ and goes and installs all of the packages referenced in _package.json_ into the `node_modules/` directory. 

**Where can I find cool NPM packages**

https://www.npmjs.com/


## Typings

Typings is a tool to manage .d.ts _(typings)_ files. It works alot like NPM. 

    npm install -g typings

If you are setting up a new project, you would say:

    typings init

This creates a _typings.json_ file, which serves the same purpose as _package.json_ for **npm**. It tracks which typings are installed so that other developers can install them as well, without these typings files having to be tracked in source control. After that, you would say, from that same directory where you called `typings init`:

    typings install --save --ambient <package-name>

The `--save` flag is to put an entry in the _typings.json_ file. The `--ambient` flag is to tell typings to look in the DefinitelyTyped repository for the package specified. Most projects are there. Alternatively, if you have a .d.ts file from somewhere else, you can say:

    typings install --save file:/path/to/some/local/dts

This creates a subdirectory under each of typings/browser and typings/main, and adds an entry to the typings/browser.d.ts and typings/main.d.ts files. These files (browser, or main, depending on whether your code is client or server) are then `/// <reference`d from your source files.

## Node.js

Node.js is a way to write programs in javascript. To write a program, you simply create a javascript file, e.g. `hello.js`

    // our first node program
    console.log('Hello, world!');

Then we run the program by invoking node with the program file:

    node hello.js

And we will see our output. This is the basics. The power comes when you start to employ the many packages available as part of node and online. In particular, if you want to create a web server, there is the _http_ package that is installed as part of node, but on top of that is the _express_ package:

    npm install --save express

Which provides support for routes and template engines and middleware, all things that make server development much more productive. When using a component inside your project, you reference it using the `require` function, e.g. **Hello, world** in express:

    var express = require('express');
    var app = express();
    
    app.get('/', function (req, res) {
      res.send('Hello World!');
    });
    
    app.listen(3000, function () {
      console.log('Example app listening on port 3000!');
    });


## Gulp

Gulp is a tool that allows you to write javascript to do build tasks. It is cross-platform, and there is support for gulp in VS Code. It is like **node.js** because it has the same kind of plug-in model, and it uses npm for the plugins. Of course it all begins with:

    npm install -g gulp

After that, in your project root directory, you will create a file called _gulpfile.js_ . This file contains _tasks_ which are generally of the form:

    gulp.task('taskname', function () {
        // do some compile/build/merge/whatever
    });

Once you have a _gulpfile.js_ with some _tasks_ in it, then you can say:

    gulp taskname

to execute the task in question. There is much more to it than that. In particular, there are many npm packages to perform certain kinds of build tasks, e.g. gulp-typescript, and gulp-sourcemaps . There are many helpful tutorials online. To use a given package, e.g. gulp-typescript, we first install the package:

    npm install --save-dev gulp-typescript

the `--save-dev` flag also saves info into the package.json file, but it gets saved to a different part that applies to build-time, rather than run-time, components. `npm install` will still install the build-time components. 

Once we have installed the plug-in, we reference it in our _gulpfile_ as we would in a **node.js** program:

    var ts = require('gulp-typescript');

    // do stuff with the typescript component
    var project = ts.createProject( ... 

