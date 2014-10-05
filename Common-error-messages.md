##### `npm WARN optional dep failed, continuing fsevents@0.2.1``

__tl;dr__: ignore it - it just means you don't use OS X.


comes from [watchify](https://www.npmjs.org/package/watchify) which uses --> [chokidar](https://www.npmjs.org/package/chokidar). `Chokidar` has an optional dependency to [fsevents](https://www.npmjs.org/package/fsevents).

`fsevents` is a native library for file access on Mac OS and `chokidar` uses it to receive file events faster on OS X. So it is okay if this optional dep fails on Linux.

For more info see their [`package.json`](https://github.com/pipobscure/fsevents/blob/master/package.json)
 and the [implementation](https://github.com/paulmillr/chokidar/blob/master/index.js)