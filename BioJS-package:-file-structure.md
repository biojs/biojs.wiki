BioJS package should conform to the following file structure.

In almost all packages you will find these following six items:

* [`package.json`][package.json]: Information about your package: author, version, …
* `lib` : Folder including your real source code
* `.gitignore`: Files that should be ignored by the git versioning system
* `LICENSE`: The license under which you want your source code to be distributed, e.g. MIT or Apache 2

[package.json]: https://github.com/biojs/biojs/wiki/BioJS-sections-in-the-package.json

You probably never have to modify the last two:

* `node_modules`: all npm packages of your packages
* `build`: target dir for all browserified, minified js or css resources

You can find an overview of all automatically configured npm tasks [here](https://github.com/biojs/slush-biojs).

### Optionally you might find

* [`examples`][examples] (previously: `snippets`): Folder containing visualization examples
* `test`: Folder containing unit tests
* [`css`][css]: Folder contain all stylesheets (SASS and LESS files can be added via transforms)
* `src`: Sometime used as main source folder or by projects with Coffee-Script (those projects transpile the source folder `src` to `lib`)

[css]: https://github.com/biojs/biojs/wiki/Adding-CSS-stylesheets
[examples]: https://github.com/biojs/biojs-sniper