How to use the traceur to compile to JavaScript files from the command line.

Traceur includes a shell script `traceur` to let you compile JavaScript code with ES6 and Traceur experimental features down to vanilla ES5. To use the generated file you will need to include a runtime file (bin/traceur-runtime.js). This runtime file contains polyfills as well as helper functions which reduce the generated code size.

## Compiling Files

First, make sure you have [Node](http://nodejs.org) installed. Then create a Javascript file with some ES6 features extensions in it. For example:

```javascript
// greeter.js
class Greeter {
  sayHi(name = 'Anonymous') {
    console.log(`Hi ${name}!`);
  }
}

var greeter = new Greeter();
greeter.sayHi();
```

Invoke the compiler like so:

```bash
  $ ./traceur --out out/greeter.js --script greeter.js
```

This will create an `out/` directory containing `greeter.js` which has all ES features compiled to plain ES5 JavaScript.

By default, the input files to the command line compiler are treated as anonymous modules, and thus get wrapped. If you want to treat these files as script (global code) use one or more `--script <filename>` command line flags.

## Using Compiled Files

We can test the `greeter.js` we just compiled with a minimal HTML page like:

```html
<html>
  <head>
    <script src="bin/traceur-runtime.js"></script>
    <script src="out/greeter.js"></script>
  </head>
  <body>
  You should see "Hi Anonymous!" in your console.
  </body>
</html>
```

# NodeJS API

The NodeJS API for compiling is the following:

```javascript
var traceur = require('traceur');
var fs = require('fs');

var contents = fs.readFileSync('es6-file.js').toString();

var result = traceur.compile(contents, {
  filename: 'es6-file.js',
  sourceMaps: true,
  // etc other Traceur options
  modules: 'commonjs'
});

if (result.error)
  throw result.error;
fs.writeFileSync('out.js', result.js);
fs.writeFileSync('out.js.map', result.generatedSourceMap);
```