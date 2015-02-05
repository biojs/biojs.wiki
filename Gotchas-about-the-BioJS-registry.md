(For visualization snippets, see the BioJS [sniper][sniper]).
[sniper]: https://github.com/greenify/biojs-sniper

General facts
--------------

The registry

* lists all packages with the keyword `biojs` (and `bionode`)
* searches for new packages two minutes
* looks for updates of known packages every minute
* updates the entire information (github history, npm history) every hour

How to publish
--------------

```
npm publish
```

[See this guide](http://edu.biojs.net/series/101/60_publish_it.html)

Common problems
----------------

* your browser uses caching and you still see the old version - use either the incoginto mode or disable caching in your developer console
* you can browse the [registry log](http://workmen.biojs.net/logs) ([long list](http://workmen.biojs.net/logs?limit=10000))