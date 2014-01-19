# Getting Traceur

You can clone the git repo directly or use the github workflow. 

## Direct Clone

```sh
$ git clone git://github.com/google/traceur-compiler.git
```

You'll know it's working when computer gets nice and warm and you see a bunch of text spew by. Once it's done, you've got it!

## github workflow

Login into github and open https://github.com/google/traceur-compiler, then fork the repo into your account. Then on your computer clone your fork. See [github instructions on pull-request](https://help.github.com/articles/using-pull-requests) for more info.

To see if everything works, build and run the tests...

# Build

Traceur is self-hosted: the compiler is written in ES6 and built by compiling down to standard ES5. To build:

```sh
$ make clean
$ make
```
After the first pass you don't need `make clean` unless you are working on the build system or self-hosting module system. The `make clean` removes built files created by older compilers you may have run.

The build requires Node.js and `npm install`. We use `node_modules/traceur`, our compiler from a previous build, to build ourselves anew. The compiler has three parts, compiled `bin/traceur.js`, `src/runtime/*`, and node adapters `src/node/*`. These files are copied from `node_modules/traceur` into `build` the used to compile the current source into a new `bin/traceur.js`. Then this intermediate `bin/traceur.js` is used to recompile with current `src/node/*` and `src/runtime/*` to complete the self-hosting work.


## Running the Tests

Traceur has two kinds of tests: *unit tests* validate that various classes within Traceur do what they're supposed to do. *Feature tests* are small standalone chunks of Traceur code. The feature test suite compiles these chunks and runs them, then validates that they do what they're supposed to.

The feature tests are likely the most interesting. They show what kinds of extensions to JavaScript we're support, both what they look like and how they behave. If you want a quick introduction to what kinds of stuff we're trying, hunt through the `feature/` directory and see.

We have two ways to run the tests: using node on the command line and in the browser. The node tests are 10x faster; the browser test are easier to debug.

In addition to these tests, traceur is a self-compiling compiler. Changes to fundamental aspects, like the class system or modules, may break the compiler. In these cases, running the build twice will verify that the self-hosting is still operational. The first 'make force' rebuilds the compiler and the second 'make force' uses that result on the compiler again. Since failure results in a broken system, you need to use 'make clean' to recover, it pulls the compiler from the previous commit (which you tested right ;-).

## From the Command Line

```sh
$ make test
```

This uses [mocha](http://visionmedia.github.io/mocha/) to run the feature tests and unit tests under Node.js.

## From a Browser

The tests uses XHR to load resources so you either need to run a local web server or configure your browser
to allow access to local files.

### Local web server

There are bunch of simple web servers out there. Since we already depend on Node.js you can install the npm package [http-server](https://npmjs.org/package/http-server) by doing `npm install -g http-server`. Once installed, run the following command from the root directory of traceur and navigate to :

```sh
$ http-server
```

and navigate to [http://localhost:8080/test/runner.html](http://localhost:8080/test/runner.html) in your browser.

### Allowing File Access

Since the test scripts access other local files, you'll need to tweak your browser a bit to tell it you want to allow that before you can run the tests in a browser:

#### Configuring Chrome

You'll need to launch Chrome with an argument to let scripts load other scripts from disk: `--allow-file-access-from-files`. On Mac OS X, you can do this from the Terminal using:

```sh
$ /Applications/Google\ Chrome.app/Contents/MacOS/Google\ Chrome --allow-file-access-from-files &> /dev/null &
```

#### Configuring Firefox

To run this in Firefox you need to change a preference so that the scripts can load other files outside of their directory ([strict_origin_policy](http://kb.mozillazine.org/Security.fileuri.strict_origin_policy)). To do that:

```
  # Navigate to `about:config`. (Accept the warning if shown.)
  # In the "Filter" box, enter: `security.fileuri.strict_origin_policy` and hit enter.
  # If it's value is currently `true`, double-click the result line to toggle it to `false`.
```

#### Running the Tests in the Browser

Now that you've got your browser loosened up, open a test page. To run the unit tests and feature tests, open:

```
test/runner.html
```