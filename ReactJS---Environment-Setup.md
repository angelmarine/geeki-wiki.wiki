1. Install NPM and NodeJS

2. Install global packages
- babel
- babel-cli

3. Add Dependencies and Plugins
- webpack: for compiling JS modules and bundle them in one JS module
- react-dom
- babel-core
- babel-loader
- babel-preset-react
- babel-preset-es201x

4. Create folders/files
- index.html: main HTML page
- app.js: entry point
- webpack.config.js: for webpack configuration
- .babelrc: for babel configuration

5. Set compiler, server and loader in webpack.config.js
- set entry point
- set output path
- set server config
- set loader for modules

webpack.config.js

```JavaScript
var path = require('path');

module.exports = {
    // entry point for webpack to start bundling
    entry: './index.js',

    // path and filename for output
    output: {
        path: path.resolve(__dirname, 'dist'),
        filename: 'bundle.js'
    },

    // configuration of rules for modules
    module: {
        rules: [
            {
                // Configuration for files with .js extension
                // Use babel-loader to transpile and with presets 'react' and 'es2015'.
                test: /\.js$/,
                loader: 'babel-loader', 
                options: {
                    presets: ['react','es2015']
                }
            }
        ]
    }
};
```

6. Set package.json

```Javascript
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "webpack --config webpack.config.js" //adding this line will allow us to use 'npm run build' to create webpack bundle using configuration from webpack.config.js.
  }
```
