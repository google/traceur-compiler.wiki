# Getting Traceur

You can clone the git repo doing

```sh
$ git clone git://github.com/google/traceur-compiler.git
```

You'll know it's working when computer gets nice and warm and you see a bunch of text spew by. Once it's done, you've got it!

To see if everything works, try running the tests...

# Build

Traceur is self-hosted: the compiler is written in ES6 and built by compiling this code down to standard ES5. To build:

```sh
$ make force
```

The build requires Node.js and `npm install`. The ES.next module system creates most of the dependencies when you add an export statement to traceur.js.  The other dependencies are in dep.mk.

## Running the Tests

Traceur has two kinds of tests: *unit tests* validate that various classes within Traceur do what they're supposed to do. *Feature tests* are small standalone chunks of Traceur code. The tests compile and run them, and validate that they do what they're supposed to.

The feature tests are likely the most interesting. They show what kinds of extensions to JavaScript we're support, both what they look like and how they behave. If you want a quick introduction to what kinds of stuff we're trying, hunt through the `feature/` directory and see.

## From the Command Line

```sh
$ make test
```

This uses [mocha](http://visionmedia.github.io/mocha/) to run the feature tests and unit tests under Node.js.

## From a Browser

The tests uses XHR to load resources so you either need to run a local web server or configure your browser
to allow access to local files.

### Local web server

There are bunch of simple web servers out there. Since we already depend on Node.js you can install the npm package [http-server](https://npmjs.org/package/http-server) by doing `npm install -g http-server`. Once installed, run the following command on from the root directory of traceur and navigate to :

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

#### Running the Tests

Now that you've got your browser loosened up, open a test page. To run the unit tests and feature tests, open:

```
test/runner.html
```
