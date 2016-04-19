# Modules
Take a look at module **example** [here](https://github.com/Antyfive/teo-demo-app/tree/master/apps/demo/modules/index).

By default, all modules should be placed inside _modules/_ directory.

However, you can change this parameter in the app's configuration file. Just set in your configuration file `modulesDirName` property. 

E.g. `modulesDirName: "myModules"`.

## Module description
Teo.JS has built-in *HMVC* support. Modules will be mounted and run automatically on the application start.
Each module will have it's own URL prefix. So you don't need to care about special, and unique URL namespace.

Imagine, that you have a module, which name is _users_. In this case it will have _**users/**_ namespace. 
All your routes will be available through this namespace. E.g. _http://localhost:3000/users/_.

## Module file structure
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
Index file is an entry point to your module.
Basically, it's used for handling of some specific logic, which can be added as a middleware.
```javascript
module.exports = function(client, db) {
    logger.log("users module has been mounted");
    // "this" has app's context
    // add middleware function, and some extra logic here
    this.middleware(function* (next) {
        logger.log("some middleware");
        yield next;
    });
};
```
##### router.js

Your router will be mounted automatically on the system start.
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
## Default Configuration Properties
```
{
    // feel free to specify another name for your modules directory
    modulesDirName: "modules"
    // this module namespace will be replaced with an empty string. I.e. "http://mysite.com/index" module will be available as "http://mysite.com/" instead.
    indexPageModuleName: "index"
}
```