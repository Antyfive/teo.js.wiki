Teo.JS **ReqContext** object is an extended http.IncomingMessage (**req**) object, which is received as a first argument of the route handler.

It parses a request body, as well as multipart requests. You shouldn't call any API method for it. Everything is done under the hood. The only thing you should to is to send with your request a valid HTTP header.

ReqContext also provides a set of custom object properties, which contains a parsed URL, request content type, etc.

## API
## parsedUrl :: Object
A fully parsed URL object. See [url module](https://nodejs.org/api/url.html#url_url_parse_urlstring_parsequerystring_slashesdenotehost) for details.

## pathname :: String
A pathname extracted from the parsed URL object.

## contentType :: String
A value of a `content-type` header.

## query :: String
An object with parsed GET parameters
`http://localhost:3100/?myParam=1&myParam2=2`
Will parse it to `req.query` object:
```javascript
{
    "myParam": "1",
    "myParam2": "2"
}
```

## params :: Object
Contains a parsed route parameters object from the request URL.
For instance, in your controller, you have registered a handler:
```javascript
router.get("/users/:id", function* (req, res, next) {
    console.log(req.params.id); // :id parameter
});
```
## body :: Object
Contains a parsed request body. It can be a parsed JSON object, if the content-type header is `"application/json"`. Or, a parsed URL query string with [querystring](https://nodejs.org/api/querystring.html#querystring_querystring_parse_str_sep_eq_options) module.

### Multipart
All http requests, which contains `multipart/form-data` header a parsed with [multiparty](https://github.com/andrewrk/node-multiparty) module.

As per `multiparty` documentation, a ReqContext object, in this case, will have additional properties.
## fields :: Object
Is an object where the property names are field names and the values are arrays of field values.
## files :: Object
Is an object where the property names are field names and the values are arrays of file objects.