The default runtime for Traceur, `bin/traceur-runtime.js`, adds functions to avoid code-bloat in generated code as well as support for module loading and polyfills for new ES6 features. Some users are very sensitive to runtime size and they also do not use all of the ES6 features. These users can create runtimes that are smaller than the default runtime.

The procedure is trial and error: 
* `make clean`
* `make bin/traceur-runtime.js`
* create a script that repeats the same command as the Makefile uses to build the default runtime.
* change the script to remove runtime source files you don't need.
* test and enjoy

Note that the runtime you create can fail with any Traceur update. It would be prudent to have a test procedure you can use to verify your custom runtime with eace Traceur update.
