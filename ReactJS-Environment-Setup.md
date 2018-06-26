## 1. Install NPM and NodeJS
```Javascript
npm init     //initiate npm and make package.json file
```

## 2. Install React and React-Dom

```Javascript
npm install --save react
```

```Javascript
npm install --save react-dom
```

## 3. Install Babel and Plugins
```Javascript
// install babel
npm install -g babel // Babel
npm install -g babel-cli // Babel command-line interface

// presets and plugins
npm install --save babel-core // Babel core components
npm install --save babel-loader // need to install in order to use in 'webpack.config.js'
npm install --save babel-preset-react // need to install this preset in order to use 'react' in the '.bablerc' configuration file.
npm install --save babel-preset-es201x // need to install this preset in order to use 'es201x' in the '.bablerc' configuration file.
```

## 4. Install Webpack
```Javascript
npm install webpack --save
npm install webpack-cli --save
```

## 5. Create folders/files
- **index.html**: main HTML page
- **app.js**: entry point
- **webpack.config.js**: for webpack configuration
- **.babelrc**: for babel configuration

## 6. Set compiler, server and loader in webpack.config.js
- set entry point
- set output path
- set server config
- set loader for modules

**webpack.config.js**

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

## 7. Set package.json

```Javascript
"scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "build": "webpack --config webpack.config.js" //adding this line will allow us to use 'npm run build' to create webpack bundle using configuration from webpack.config.js.
  }
```
