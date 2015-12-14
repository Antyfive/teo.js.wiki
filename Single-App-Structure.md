In this section we will go through application's design.

Here is a simple scheme to explain how to design your apps with Teo.JS:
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

## App Structure In Details
Let's take a detailed look with simple code snippets.
### Config
Place your config files inside _config/_ directory.

Teo.JS configs are built on the top of [node-config](https://github.com/lorenwest/node-config) module! Feel free to create  your own configuration files for different environments.