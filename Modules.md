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