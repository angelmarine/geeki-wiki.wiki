# Building
- Building involves processing(compile/generate code/package) product codes and preparing them for deploying.
- Assistive build tools: Webpack, Browserify, Brunch.

## Webpack
### Traditional dependency management
- Previously, Javascript dependencies were managed in HTML by importing with \<script\> tags in specific order.
```HTML
<script src="jquery.min.js"></script>  
<script src="jquery.some.plugin.js"></script>  
<script src="main.js"></script>  
```
- This causes HTTP requests overheads.
- Dependencies on static files also required manual referencing in HTML files.

### Easy dependency management by Webpack
- Webpack builds all assets into one Javascript file which contains all the information about the dependency graph.
- Allow usage of 'require()' to point to dependent files of all types Javascript, images, fonts and CSS (Browsers do not support 'require()')
- With Webpack, managing Javascript dependencies can be as simple as importing one 'bundled' Javascript file.
```HTML
<script src="bundle.js"></script>  
```

### Extensions
- By default, Webpack can 'require()' only Javascript files. 
- We need to configure loaders for different types of file in 'webpack.config.js' file
- We can also configure plugins for bundle optimization, assets management and injection of environment variables.

```Javascript
const path = require('path');

module.exports = {
  output: {
    filename: 'my-first-webpack.bundle.js'
  },
  // configure loader for '.txt' files.
  module: {
    rules: [
      { test: /\.txt$/, use: 'raw-loader' }
    ]
  }
  // configure plugins for HTML
  plugins: [
      new HtmlWebpackPlugin({template: './src/index.html'})
    ]
};
```

# Deploying
- Deploy involves taking all of product codes and either copy them to a server, or execute them on a server.
- There are few ways to deploy a website.
1. Deploy using hosting service
2. Deploy using third-party deployment services
3. Deploy on local server (local laptop/PC)

### Deploy using hosting service
1. Buy a domain name.
2. Buy a web hosting plan from hosting company.
3. Upload website files to hosting company's web server using FTP
4. Hosting company's web server will serve the contents to web users.

### Deploy using third-party deployment services
1. Third-party deployment services allows deployment of website using their domain.
2. For example, Heroku allows websites to be hosted in Heroku domain as [app-name].herokuapp.com.
3. Website code could be uploaded to Heroku app manually or using Git and it will be deployed on Heroku.
4. Customized domain name other than [app-name].herokuapp.com could be used if you own personal domain name.
5. Other useful services include Github Page.

### Deploy on local server
- Not preferred, lack in scalability and stability
- Refer to this [link](https://blog.mindorks.com/how-to-convert-your-laptop-desktop-into-a-server-and-host-internet-accessible-website-on-it-part-2-cdb4b3633fa9)


### References
- Building: [Link 1](https://blog.andrewray.me/webpack-when-to-use-and-why/)
- Deploying: [Link 1](https://css-tricks.com/deployment/) [Link 2](https://developer.mozilla.org/en-US/docs/Learn/Getting_started_with_the_web/Publishing_your_website)