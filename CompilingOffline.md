How to use the traceur to compile to Javascript from the command line.

Traceur includes a shell script `traceur` to let you compile Javascript code with Traceur extensions down to vanilla Javascript. You can then use this Javascript directly without needing to include the compiler.

## Compiling Files

First, make sure you have [Node](http://nodejs.org) installed. Then create a Javascript file with some Traceur extensions in it. For example:

```javascript
// greeter.js
class Greeter {
  sayHi() { console.log('Hi!'); }
}

var greeter = new Greeter();
greeter.sayHi();
```

Invoke the compiler like so:

```bash
  $ ./traceur --out out/greeter.js --script greeter.js
```

This will create an `out/` directory containing `greeter.js` which has all Traceur extensions desugared to plain Javascript.

## Using Compiled Files

We can test the `greeter.js` we just compiled with a minimal HTML page like:

```html
<html>
  <head>
    <script src="bin/traceur-runtime.js"></script>
    <script src="out/greeter.js"></script>
  </head>
  <body>
  You should see "Hi!" in your console.
  </body>
</html>
```

Load that in a browser and you should see "Hi!" in your console.