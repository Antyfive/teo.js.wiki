Teo.JS middleware system was inspired by Express.js middleware. The only difference is, that Teo.JS middleware accepts a **generator** function, instead of the simple anonymous function.

The middleware works just in the same as in Express.js - on the request, Teo.JS runs all recently added middlewares, and if middlewares chain was finished, framework initializes the request handler.

In case if an error was thrown inside the middleware function, Teo.JS will finish the request with **500** code.

## API
### add(function* () {})

## Usage Example
Please, see the real usage example [here](https://github.com/Antyfive/teo-demo-app/blob/master/apps/demo/app.js).

#### Quick example
```javascript
middleware.add(function* (req, res, next) {
    yield next; // proceed to the next middleware function
});
```
