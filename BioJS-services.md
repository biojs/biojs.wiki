Frontends:
-----------

* [biojs.net](https://github.com/biojs/edu) Our main website with overviews, news, announcements :)
* [biojs.io](https://github.com/biojs/registry-ui) A interactive registry of all BioJS packages
* [edu.biojs.net](https://github.com/biojs/biojs.net) A education portal containing learning materials

Backends
--------

* [workmen.biojs.net](https://github.com/biojs/registry-workmen) The backend for the BioJS registry
* [sprunge.biojs.net](http://sprunge.biojs.net/) A web clipboard to share files. Hosted by @greenify
* [sniper](https://github.com/biojs/biojs-sniper) The local version of the registry
* [slush](https://github.com/biojs/slush-biojs) A bootstrap tool to create BioJS projects
* [parcelify-cdn](https://github.com/greenify/parcelify-cdn) Parcelify as a service. Provides CSS resources for a package as CDN (like browserify-cdn)
* [stats.biojs.net](https://github.com/biojs/biojs-stats) A tiny tool to generate some statistics about the BioJS packages

(The registry & workmen both depend on [biojs-util-snippets](https://github.com/biojs/biojs-util-snippets)).

Work in progress
----------------

* [biojs2galaxy](https://github.com/biojs/biojs2galaxy) A tool to convert a BioJS package to Galaxy
* [Package builder](https://github.com/biojs/pkg-builder) A tool to bundle multiple packages into one (reason: create one optimized build & avoid duplicated dependencies)

Broken backends
------------------

Pick up the idea and fix it :)

* [proxy.biojs.net](http://proxy.biojs.net/) A CORS proxy
* [screenshooter.biojs.net](http://proxy.biojs.net/) A tool to provide screenshots of BioJS components

NPM packages
--------------

* [biojs-events](https://github.com/biojs/biojs-events): Convenience wrapper for the BioJS event system
* [biojs-model](https://github.com/biojs/biojs-model): Attempt to agree on common models

### Meta packages

The meta packages were created to bundle multiple BioJS components and ship the bundled, minified code with the superfast Amazon Cloudfront CDN. However these packages aren't that popular at the moment 

* [biojs-meta-parser](https://github.com/biojs/biojs-meta-parser)
* [biojs-meta-vis](https://github.com/biojs/biojs-meta-vis)