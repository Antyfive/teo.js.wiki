Teo.JS middleware system was inspired by Express.js middleware. The only difference is, that Teo.JS middleware accepts a **generator** function, instead of the simple anonymous function.

The middleware works just in the same as in Express.js - on the request, Teo.JS runs all recently added middlewares, and if middlewares chain was finished, framework initializes the request handler.

In case if an error was thrown inside the middleware function, Teo.JS will finish the request with **500** code.

## API
### add(function* () {})

## Usage Example
Please, see the real usage example [here](https://github.com/Antyfive/teo-demo-app/blob/master/apps/demo/app.js).

#### Quick Example
```javascript
middleware.add(function* (req, res, next) {
    yield next; // proceed to the next middleware function
});
```
## Usage In A Route Handler
Route handlers support the middleware layer as well.
In case you want to add a middleware to your route handler, you should add a middleware generator function as a second argument, and a route handler as a third argument.
#### Quick Example
```javascript
router.post('/login', 
    function* (req, res, next) {
        if (!req.user) {
            res.send(409);  // send 409 Conflict since user is already signed in
        } else {
            yield next;
        }
    }, 
    function* (req, res, next) {
        myController.signup(req, res);
    }
);
```
