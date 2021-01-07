# Build Tools
You have 3 build tools for building custom builds

* `$ npm run build` - to compile and minify the ES6/ES7 source **spicr** and **spicr.min.js**
* `$ npm run compile` - to compile and minify the **spicr.scss** and other demo related sources
* `$ npm run bundle` - to execute both the above in paralel
* `$ npm run polyfill` - to build the polyfills

# Custom JS Builds
You can create your own custom builds, here's how:
* create a new file for instance `src/js/my-spicr.js`, 
* copy the content of any of the `index.js`, `standalone.js`, `standalone-legacy.js`, `standalone-matrix.js` files and customize to your need
* run the below script

* run `npm run custom-build INPUTFILE:src/my-spicr.js,OUTPUTFILE:path-to/your-build.js,FORMAT:cjs,MIN:false`
  **  `INPUTFILE` - allows you to specify the source file path
  **  `OUTPUTFILE` - allows you to specify the output file path
  **  `MIN` - when true, it will compress the output
  **  `FORMAT` - umd|cjs|esm and any format you specify or configure your rollup for

# Custom CSS Builds
You can create your own custom styling, here's a quickie:
* create a new file for instance `src/scss/my-spicr.scss`, 
* include the mixins and variables' values you need (check out the demos for more)
* run the below script

```
node compile.js INPUTFILE:src/scss/my-spicr.scss OUTPUTFILE:path-to/src/css/my-spicr.min.css MIN:true
```
Compiler options:
*  `INPUTFILE` - allows you to specify the source file path
*  `OUTPUTFILE` - allows you to specify the output file path
*  `MIN` - when true, it will compress the output