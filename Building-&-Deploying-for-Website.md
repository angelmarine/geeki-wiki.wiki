## Building 
- Building means processing(compile/generate code/package) product codes and preparing them for deploying.
- Assistive build tools: Webpack, Browserify, Brunch.

### Webpack
- Build tool
- Provide dependency graph for all assets including Javascript, images, fonts and CSS
    - allow usage of 'require()' to point to dependent files (browsers do not support 'require()')
    - previously, Javascript dependencies were managed in HTML by importing with \<script\> tags in specific order
```HTML
<script src="jquery.min.js"></script>  
<script src="jquery.some.plugin.js"></script>  
<script src="main.js"></script>  
```
    - With Webpack, managing Javascript dependencies can be as simple as importing one 'bundled' Javascript file (entry point).
    - Webpack bundles and builds all assets into one Javascript file which contains all the information about the dependency graph.
```HTML
<script src="bundle.js"></script>  
``
1. Deploy on domain server
2. Deploy using deploy