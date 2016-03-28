In this section we will go through main concepts how to build your application using Teo.JS.

Here is a simple scheme to explain how to design your app with Teo.JS:
```
apps/-|
      | app_name_dir/  |
                       | config/
                       | public/
                       | modules/
                                |
                                | users/
                                       |
                                       | controllers/
                                       | models/
                                       | templates/
                                       | index.js
                                       | router.js
                       | app.js // additional app.js for your some specific logic
node_modules/
app.js
```
Teo.JS is built with **HMVC** pattern in mind. Each module has it's own, local MVC representation.

## App Design In Details
Let's take a detailed look with simple code snippets.
### Config
Place your config files inside _config/_ directory.

Teo.JS configs are built on the top of [node-config](https://github.com/lorenwest/node-config) module! Feel free to create  your own configuration files for different environments.

##### Default Config Example
```javascript
module.exports = {
    protocol: "http",
    host: "localhost",
    port: 3000,
    //coreAppEnabled: false,  // core app for administrator purposes (in future)
    modulesDirName: "modules",
    // this module namespace will be replaced with an empty string. I.e. "http://mysite.com/index" module will be available as "http://mysite.com/" instead.
    indexPageModuleName: "index",
    dirsInModule: ["models", "controllers"], // app's directories to read and run files inside, on system start
    appFiles: ["app.js"],    // app's files to read and run automatically on system start (before any others)
    cluster: {
        enabled: false
    },
    db: {
        enabled: false,
        ormName: "waterline",
        // teo.js orm adapter
        adapterName: "teo.db.adapter.waterline",
        // Build adapter config
        adapterConfig: {
            // each teo.js ORM can have each own adapters related to the particular third party ORM
            adapters: {
                // adapters should be installed as packages via npm
                "default": "sails-disk",
                disk: "sails-disk",
                mysql: "sails-mysql"
            },
            // Connections Config
            // Setup connections using the named adapter configs
            connections: {
                myLocalDisk: {
                    adapter: "disk"
                },
                myLocalMySql: {
                    adapter: "mysql",
                    host: "localhost",
                    database: "foobar"
                }
            }
        }
    },
    templateSettings: {
        extension: "tpl",
        delimiters: "{{ }}",
        engine: "hogan",
        cache: false
    },
    // Path to local extensions directory. Should be relative to the app
    localExtensionsDirPath: "/extensions",
    extensions: [
        // e.g.
        /*{
            "name": "powered-by",   // name in registry of extensions
            "module": "teo-powered-by-extension"    // npm module
            // if you want to provide your personal, local extension
            "file": "myFileName"
        },*/
    ],
    // config for streaming. (videos etc.)
    streamer: {
        // download file instead of streaming
        forceDownload: false,
        // max age for Cache-Control
        maxAge: 3600,
        cors: false,
        // (limit) server bandwidth (bytes/second). See https://www.npmjs.com/package/throttle
        throttle: false
    }
};
```
### Serving Of Static Files
Teo.JS will handle static files for you. So, there is no need to add any special middleware for this.

Place your static files, such as CSS, JavaScript files, images etc. inside _public/_ directory. 
Path to static files is relative, and starts from _/public_.

### Modules
By default, all modules should be placed inside _modules/_ directory.

However, you can change this parameter in the app's configuration file. Just set in your configuration file `modulesDirName` property. 

E.g. `modulesDirName: "myModules"`.

#### Module description
Teo.JS has built-in *HMVC* support. Modules will be mounted and run automatically on the application start.
Each module will have it's own URL prefix. So you don't need to care about special, and unique URL namespace.

Imagine, that you have a module, which name is _users_. In this case it will have _users/_ namespace. 
All your routes will be available through this namespace. E.g. _http://localhost:3000/users/_.

#### Module file structure
```
| users/
       |
       | controllers/
       | models/
       | templates/
       | index.js
       | router.js
```
##### index.js
```javascript
module.exports = function(client, db) {
    logger.log("users module is mounted");
    // "this" has app's context
    // do some middleware, and extra logic here
    this.middleware(function* (next) {
        logger.log("some middleware");
        yield next;
    });
};
```
##### router.js
```javascript
module.exports = function(router) {
    console.log("mounted router on app start");
    router.get("/", function* (req, res, next) {

    });
    router.get("/:id", function* (req, res, next) {
        yield* this.render("index", req.params, {
            // working out of the box:
            partials: {
                menu: "menu"
            },
            test: "test"
        });
    });
};
```