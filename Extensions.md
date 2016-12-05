Teo.JS supports extensions out of the box. Regarding Teo.JS, an extension can be a special middleware, implemented for a particular purpose, or any other implementation of requirements specific to your app. You can extend the context of your application with your own mixins, etc. 

##### List of available extensions
* [teo-powered-by-extension](https://github.com/Antyfive/teo-powered-by-extension)
* [teo-html-compressor-extension](https://github.com/Antyfive/teo-html-compressor-extension)
* [teo-streamer-extension](https://github.com/Antyfive/teo-streamer-extension)
* [teo-cookie-session-extension](https://github.com/Antyfive/teo-cookie-session-extension)
* [teo-helmet-extension](https://github.com/Antyfive/teo-helmet-extension)
* [teo-cookies-extension](https://github.com/Antyfive/teo-cookies-extension)

## Extension Types

Teo.JS supports two types of extensions: a **separate** NPM modules, and **local** extensions.

### Usage of an NPM module as extension
In case you have installed a Teo.JS extension as a separate NPM package, you should update your app's config to start using it.
Here is example of the configuration in your app's config file:
```javascript
    extensions: [
        {
            // this name will be used in the registry of installed extensions
            "name": "powered-by",
            // NPM module name to load
            "module": "teo-powered-by-extension",
            // configuration object of the extension
            "config": { myExtensionParam: true }
        }
    ]
```
`config` is not required parameter. If `config` was set, it will be passed as a second argument of your `extension()` function.

### Usage of your own, not in NPM local extension
Imagine you've written your own extension, and you would like to keep it locally in your app. Teo.JS can work with local extensions as well.

In this case, your extension should be maintained in a separate folder inside your **application folder**.
An example of application folder is [here](https://github.com/Antyfive/teo-demo-app/tree/master/apps/demo).

The parameter called `localExtensionsDirPath` is responsible for a folder name, where Teo.JS will search for your extension.

By default, it is `localExtensionsDirPath: "/extensions"`.

So you should create a folder, and set a folder name equal to your configuration. E.g. `extensions`.

The only difference with previous config example is you should provide `file:` instead of `module:`.
Here is an example of configuration, with changed folder name for local extensions:
```javascript
    // path to local extensions directory. Should be relative to the application folder
    localExtensionsDirPath: "extensions",
    extensions: [
       // NPM extension
       {
            // this name will be used in the registry of installed extensions
            "name": "powered-by",
            // NPM module name to load
            "module": "teo-powered-by-extension",
            // configuration object of the extension
            "config": { myExtensionParam: true }
       },
       // local extension
       {
            // this name will be used in the registry of installed extensions
            "name": "local-extension",
            // file name to load
            "file": "myLocalExtension"
       }
    ]
```

## Creating Your Own Extension
The API required by Teo.JS is very simple. Your module should export only single API method called `extension`.
It can be a simple function, or a **generator function**.

Here is a brief example:

```javascript
module.exports = {
    extension(appContext, config = {}) { 
        // implementation goes here 
    }
};
```
`appContext` here is an app's API, so you have access to middleware API, database API, modules API, etc.

All extensions will be executed when you **start** the application **before** the server is started.
