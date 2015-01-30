Expose your events
------------------

The registry now listen to every snippet that contains `//@biojs-instance=<variable>` and display the event console on the first received event.

Have a look at the [MSA component](http://biojs.io/d/biojs-vis-msa) or the  as an example.

Listen to events
----------------

```
objs.on("name", function(data) {

})
```

[learn more](https://github.com/biojs/biojs-events)