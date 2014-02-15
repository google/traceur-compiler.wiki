# Site
The site http://google.github.io/traceur-compiler serves content from the `gh-pages` branch of this repository.
The top level `index.html` file redirects to the wiki GettingStarted page, so authoring site docs is just editing the wiki pages. The wiki pages in turn can link back to the `.html` files on the site for demos. For example, you can [try the repl](http://google.github.io/traceur-compiler/demo/repl.html) page 

# Updating 
* Content: edit the wiki pages
* Demos: One patch on the gh-pages branch adds compiled files, so rebase the `gh-pages` branch from `master` branch, then rebuild and commit result. 