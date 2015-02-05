Expose your events
------------------

The registry now listen to every snippet that contains `//@biojs-instance=<variable>` and display the event console on the first received event.

Have a look at the [MSA component](http://biojs.io/d/biojs-vis-msa) or [Muts-Needle](http://biojs.io/d/muts-needle-plot) as an example.

Listen to events
----------------

```
objs.on("name", function(data) {

})
```

if you want to proxy events:

```
objs.onAll(function(evtName, data) {

})
```

[learn more](https://github.com/biojs/biojs-events)