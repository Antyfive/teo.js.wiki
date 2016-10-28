In this section, we will go through main concepts how to build your application using Teo.JS.

## Application Example
You can take a look at the example of application [here](https://github.com/Antyfive/teo-demo-app).

## Application Structure
```
apps/-|
      |____demo
           | |____app.js
           | |____config
           | | |____default.js
           | | |____development.js
           | | |____production.js
           | |____modules
           | | |____index
           | | | |____index.js
           | | | |____models
           | | | | |____visitsModel.js
           | | | |____router.js
           | | | |____templates
           | | | | |____index.tpl
           | |____public
           | | |____css
           | | | |____bootstrap.min.css
           | | | |____sticky-footer-navbar.css
           | | |____js
           | | | |____bootstrap.min.js
           | |____templates
           | | |____footer.tpl
           | | |____layout.tpl
           | | |____menu.tpl
node_modules/
app.js
```
Teo.JS is built with **HMVC** pattern in mind. Each module has it's own, local MVC representation.

## App Design In Details
Let's take a detailed look at simple code snippets.
### Config
Place your config files inside _config/_ directory.

Teo.JS configs are built on the top of [node-config](https://github.com/lorenwest/node-config) module! Feel free to create  your configuration files for different environments.

##### Config Example
All available options are listed in this example:
```javascript
module.exports = {
    server: {
        protocol: "http",
        host: "localhost",
        port: 3000,
        // in case of HTTPS
        keyPath: "",
        certPath: ""
    },
    //coreAppEnabled: false,  // core app for administrator purposes (in future)
    modulesDirName: "modules",
    // this module namespace will be replaced with an empty string. I.e. "http://mysite.com/index" module will be available as "http://mysite.com/" instead.
    indexPageModuleName: "index",
    appFiles: ["app.js"],    // app's files to read and run automatically on system start (before any others)
    cluster: {
        enabled: false
    },
    // this particular DB configuration example was taken from https://github.com/Antyfive/teo-demo-app/blob/master/apps/demo/config/default.js
    db: {
        enabled: true,
        adapterConfig: {
            //adapterName: "teo.db.adapter.waterline",  // example of the local adapter config
            //adapterPath: "/absolute/path/to/adapter/directory",
            //adapterPrefix: "teo.db.adapter.",
            adapterModule: "teo-db-adapter-waterline",
            waterlineAdapters: {
                "default": require("sails-disk"),
                disk: require("sails-disk")
            },
            connections: {
                myLocalDisk: {
                    adapter: "disk"
                }/*,
                 myLocalMySql: {
                 adapter: "mysql",
                 host: "localhost",
                 database: "foobar"
                 }*/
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
### Serving Of The Static Files
Teo.JS will handle static files for you. So, there is no need to add any special middleware for this.

Place your static files, such as CSS, JavaScript files, images, etc. inside _public/_ directory. 
A path to static files is relative and starts from _/public_.

E.g. `http://localhost:3000/public/myFolder/something`.

## API
### start()
Starts the application. Initialise server, connect to DB if it's enabled in the config.
### restart()
Restarts the application. Restart server connection with reconnecting to DB if it's connected.
### stop()
Stops the application. Closes DB connection, if available, and the server.
### shutdown()
Stops the application, and ends the process.