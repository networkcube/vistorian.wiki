# In a Nutshell

Networkcube stores data in your browser's local storage. The general data structure is dynamic multi variate network with nodes, links, node locations, times, and node pairs. Those entities exist as proper data objects that have attributes associated to them. A visualization is stand-alone website that manages data via networkcube; importing and querying. Networkcube handles messages between views automatically and provides some built-in and ready-to-use visualizations already.

Networkcube is written in [TypeScript](https://www.typescriptlang.org). [Information on TypeScript and other coding resources is found here](TypeScript and Coding Resources) 

# Setting up Development Environment

## From the very beginning

Install [Visual Studio Code](https://code.visualstudio.com/)

Install [node.js and npm](https://nodejs.org/en/)

Install [Git](https://git-scm.com/)

Read [Quick crash course in NPM, Typings, Node.js, and Gulp](https://github.com/nathalieriche/networkcube-dev/wiki/Quick-crash-course-in-NPM,-Typings,-Node.js,-and-Gulp)

Execute these commands to install necessary tools (typescript, typings, gulp)

    npm install -g typescript
    npm install -g gulp
    npm install -g typings

Clone the git repo

    git clone https://github.com/nathalieriche/networkcube-dev.git

## Once you have everything installed and a local copy of the GIT repo

In the root of the networkcube-dev directory:

    npm install
    cd src/server
    typings install


## Environment variables

_**A few environment variables are required in order for the server to connect to MongoDB and to Azure storage. These environment variables contain credentials, so you can ask Charles for their contents.**_

## How to build

Building is done with Gulp. New build commands should be added to _gulpfile.js_ to ensure that they work across platforms (Mac and Windows). 

To see a list of all build tasks:

    gulp --tasks

Common build commands 

    gulp server // build server code
    gulp networkcube // build networkcube.js
    gulp visualizations // build all the visualizations js files
    gulp connectoscope // build connectoscope js files
    gulp vistorian // build vistorian js files

To build individual visualizations, do `gulp viz-` + the name of the visualization, e.g.

   gulp viz-matrix

Gulp is very powerful and it is possible to set up 'watch' tasks, similar to `tsc --watch` . An example in the gulpfile is 

    gulp server-watch

Feel free to add your own new commands

## How to run the web server

To run the webserver, from the root directory, simply run

    node app

By default it will go to the connectoscope site. If you would rather it go to vistorian, set the environment variable **NCUBE_SITEVECTOR** to **vistorian**

## How to run and debug the server inside VSCode

It is possible to debug the server code inside Visual Studio Code. Start by hitting F5. The first time you do this it will prompt you as to which sort of project it is: select Node.js. Then it will create a file called *launch.json* in the *.vscode/* directory. This is what I have in my *launch.json*:

    {
        "version": "0.2.0",
        "configurations": [
            {
                "name": "Launch",
                "type": "node",
                "request": "launch",
                "program": "${workspaceRoot}/app.js",
                "stopOnEntry": false,
                "args": [],
                "cwd": "${workspaceRoot}",
                "runtimeExecutable": null,
                "runtimeArgs": [
                    "--nolazy"
                ],
                "env": {
                    "NODE_ENV": "development"
                },
                "externalConsole": false,
                "sourceMaps": true,
                "outDir": null
            },
            {
                "name": "Attach",
                "type": "node",
                "request": "attach",
                "port": 8080,
                "sourceMaps": false,
                "outDir": null,
                "localRoot": "${workspaceRoot}",
                "remoteRoot": null
            }
        ]
    }

The most interesting point is

                "program": "${workspaceRoot}/app.js",
    
For more information, check out [Debugging in Visual Studio Code](https://code.visualstudio.com/Docs/editor/debugging)

_**NOTE: currently sourcemaps are broken so that when debugging the Node server inside VS code, you are not able to step and set breakpoints in the .ts files, but you have to debug the generated .js files.**_

## How to build directly from inside VSCode

Ctrl+Shift+B on Windows, or Cmd+Shift+B on Mac, will invoke the Run Build Task command. The first time you do this, VSCode will prompt you to create a *tasks.json* file in the *.vscode/* directory. If you look at this file, you will see a bunch of different JSON objects for a bunch of different task runners. This is the one I set up to run the gulp tasks:

    {
        "version": "0.1.0",
        "command": "gulp",
        "isShellCommand": true,
        "tasks": [
            {
                "taskName": "networkcube",
                // Make this the default build command.
                "isBuildCommand": true,
                // Show the output window only if unrecognized errors occur.
                "showOutput": "silent",
                // Use the standard less compilation problem matcher.
                "problemMatcher": "$tsc"
            },
            {
                "taskName": "connectoscope",
                "isBuildCommand": false,
                "showOutput": "silent",
                "problemMatcher": "$tsc"
            },
            {
                "taskName": "vistorian",
                "isBuildCommand": false,
                "showOutput": "silent",
                "problemMatcher": "$tsc"
            },
            {
                "taskName": "visualizations",
                "isBuildCommand": false,
                "showOutput": "silent",
                "problemMatcher": "$tsc"
            },
            {
                "taskName": "server",
                "isBuildCommand": false,
                "showOutput": "silent",
                "problemMatcher": "$tsc"
            }
        ]
    }

In this case, because the *networkcube* task has `isBuildCommand:true`, Ctrl+Shift+B will build connectoscope. Errors are available by clicking the little 'x' glyph in the status bar in the bottom left of the window. Sometimes I want to focus on server code, so I will swap `isBuildCommand` values for the *networkcube* task and the *server* task.

VSCode also has the Run Task command: [F1]Run Task, which will list all of the tasks in your *gulpfile* and allow you to run the one of your choosing.

## The NIFTI Conversion code

Where is the part of the system which processes NIFTI files and converts them into networkcubegraph files. This code, it turns out, lives in an entirely different repo, the Linkwave repo. If you don't have access, talk to Nathalie Riche.



# Code structure
Networkcube contains the following directories: 

* `core` contains the core functionalities
* `debug` contains features for debugging and automatic testing
* `icons` contains graphics used in the visualizations
* `visualizations` contains the build-in visualizations


## Core 

The `core` directory contains the final `networkcube.js` file, which results from a set of .ts files compiled together. 
See below.

### core/classes

Each .ts file in this directory encapsulates some networkcube-specific logic. All classes are eventually compiled in to the single `networkcube.js` file. The methods and classes defined in the following files are all accessed through

```typescript
networkcube.methodName(params)
```

* `analytics.ts` provides analytical means for calculating metrics on your network
* `colors.ts` contains some pre-defined color schemes 
* `datamanager.ts` manages the data storage in local storage
* `dynamicgraph.ts` contains the in-memory data structures of the network
* `importers.ts` contains methods for loading data formats into networkcube's `DataSet` objects.
* `main.ts` provides some high-level methods such as creating visualizations and importing data.
* `messenger.ts` contains methods for sending and managing messages between windows
* `motifs.ts` contains methods related to finding and matching graph motifs in the network (w.i.p.)
* `ordering.ts` contains methods and variables to optimze a linear ordering of data elements.
* `queries.ts` contains methods for querying nodes, links, etc.. and their attributes on the network
* `search.ts` provides search functionality
* `utils.ts` provides util methods.

### core/fonts

Contains fonts used by webgl.

### core/helper

Contains helper classes that should be detached from the project later.

### core/lib

Contains libraries used by the networkcube, e.g. jQuery, d3, thee.js, etc..

### core/scripts

Contains typescript definition files for the external libraries just mentioned.

## DynamicNetwork Class

_coming soon_



# Visualizations

This directory contains a sub-directory for every built-in visualization. 

Information on how to [create a visualization is found here](Creating Visualizations). Information on how to [use visualizations is found here](Visualization Manual).