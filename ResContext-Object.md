Teo.JS **ResContext** object is an extended http.ServerResponse (res) object, which is received as a second argument of the route handler.

## API
### json(body|*)
Sends a stringified object with correct content type
### send()
res.rend method is a multipurpose method for sending the response.
It understands different order of arguments. It sets for you a correct `Content-Type`(if it wasn't provided), and a `Content-Length` headers. Also, it sets a default response code to 200. You can pass even a buffer or a stream as a response body.

#### Supported order of arguments

##### res.send(body|*) 
Accepts body as a first argument. It can be a string, object, buffer, stream.
In case of object, it will set an `application/json` header, and will respond with a json object.