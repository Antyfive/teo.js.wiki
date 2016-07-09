Teo.JS client is made for handling of HTTP requests. 
It provides routing, and handling of static resources like images, etc.

![Request Scheme](http://teologov.me/public/img/teo_js/Teo_JS_request_handling.png?1)

Teo.JS Client's main task is to handle each request. 

It extends `http.IncomingMessage`(req), and `http.ServerResponse`(res) objects with a custom mixins. 

The next step is to try to dispatch the request. It will try to find the request handler, and run it if it was found. 
Otherwise, if there is no registered handler, client will try to handle it as a request to the static resource. 

Finally, if there is no a static resource by a requested url, it will respond with `404` code.