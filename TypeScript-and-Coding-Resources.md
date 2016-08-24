## TypeScript

Networkcube is written in TypeScript (ts). That is a kind of object oriented language similar to JavaScript and which compiles into normal JavaScript. 

Get TypeScript and the very handy documentation here: http://www.typescriptlang.org/

After each change you need to recompile the project. Some folders in the project contain a **config.json** file. This file describes all the compiler instructions. To compile a project, go to the respective folder, see below which ones those are, and type **tsc** in your terminal/console. All conifg.json files for networkcube contain a refresh directive, i.e. whenever the code changes, the compiler recompiles and no automatic recompiling is necessary. 

### Folders with tsconfig.json files

Networkcube consists of several TS files, some of which are compiled into a unique JS file for convenience. Each config.json in networkcube creates one JS file from all the files in the folder. Below is a list of the folders with a config.json file. To compile, go to the respective folder and simply type **tsc** in your terminal.

* networkcube/core -> creates the **networkcube.js**
* networkcube/visualization/<visualizationName> -> creates one js file per visualization


## Coding Conventions


## Chrome 

Networkcube is optimized for Chrome. When developing with Chrome we have experienced some issues, related to TypeScript and the fact that files are cached. 

### Script does not update

If your js file does not get updated in the browser, but has changed on your HD, then clean the cached files in your browser:

    Preferences -> History -> Clean Browsing Data -> Cached images and files.

### Script still does not update

If the script does still not update, it may be an issue of how files are compiles. 

Make sure in your .ts files, you only include **.d.ts** files. Never include .ts files. 

    /// <reference path="../../core/networkcube.d.ts"/>

Including .ts files tells the compiler to copy the entire code from that file. In case of networkcube, that means that you should always re-compile all .ts files in order to make code changes persistent to your browser. You will have duplicated and old code pieces scattering around. To avoid this, *only include .d.ts files**.

### Clean localstorage

Sometimes you want to remove any data from your localstorage. Networkcube stores every data under the domain of the website. Let's assume you're developing/testing locally, then the domain is http://localhost All you need to do is to clean the respective fields. In the Chrome dev console:

    Resources (tab) -> Local Storage -> http://localhost

Unless you're working on other local projects that use the localstorage, you can delete all entries. Every entry is a key-value pair, while the value is your data in json format. 

A key to a data entry may look like this: 

    1449062894749_New Network 1_networkcube.linktable

Networkcube also stores non-data values. E.g. messages and browsing history data. Those are:

* networkcube_message -> stores the last interaction message
* jstorage_update -> stored the current session id so that each new view has access to this session.


    

