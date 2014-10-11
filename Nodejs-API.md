# 1.0.0 API

This example code is in `demo/public-api.js`:
```js
var traceur = require('traceur');

var src = 'function foo() { return 1; }';
// To list options, use command line ./traceur --help
var options = {};

var compiled = traceur.compile(src, options);

console.log('Traceur input ', src);
console.log('Traceur options ', options);
console.log('Traceur output ', compiled);
```

# Unstable NodeJS API

The NodeJS API for compiling is the following:

```javascript
var traceurAPI = require('../src/node/api.js');
var fs = require('fs');

var srcPath = 'es6-file.js';
var destPath = 'out.js';

var contents = fs.readFileSync(srcPath).toString();

// Create a compiler with your options
var compiler = new traceurAPI.NodeCompiler({
  sourceMaps: true,
  // etc other Traceur options
  modules: 'commonjs'
});

// Transcode some source.
var compiled = compiler.compile(contents, srcPath, destPath); 
// Retrieve the sourcemap.
var sourceMap = compiler.getSourceMap();

fs.writeFileSync(destPath, compiled);
fs.writeFileSync(destPath + '.map', sourceMap);
```

The `NodeCompiler` also has `compileSingleFile(inputFilePath, outputFilePath, errBack)`.