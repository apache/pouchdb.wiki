PouchDB follows [semantic versioning](http://semver.org/). Major version releases indicate breaking changes.

**Note on auto-migration**: Persisted data is automatically migrated from old schemas to new schemas. In other words, a PouchDB database created in 1.x can be used in 4.x. However, you cannot downgrade once you have upgraded.

Overview
====

- PouchDB 4.0.0
  - PouchDB promises: `bluebird` is now `lie`
  - Removed `local_seq`
  - Removed `onChange` and `complete` callbacks
  - Removed `uptodate` event
- PouchDB 3.0.0
  - Renamed `pouchdb-nightly.js` to `pouchdb.js`
  - Removed `opts.server`
  - Removed `error.name`; use `error.status` instead
- PouchDB 2.0.0
  - Removed `PouchDB.allDbs()`
  - Prototype-based db objects
  - Prototype-based plugins API

PouchDB 4.0.0
======

* Removed `bluebird` and used `lie` as only `Promise` polyfill - ([#3839](https://github.com/pouchdb/pouchdb/issues/3839))

We previously used `bluebird` as our `Promise` polyfill in node.js because it is a fast library. However `bluebird` contains a lot of non-standard `Promise` functionality, which authors could use and then have their code break in browsers as well as iojs and future versions of node.js, which have introduced a standard `Promise` implementation.

PouchDB will always use the globally available `Promise` object where available, so if you have only used standard `Promise` functionality, this change will not break anything. If you require the extra functionality provided by `bluebird`, then you can have PouchDB use it with

```js
global.Promise = require('bluebird');
````

* Removed `local_seq` - ([#4080](https://github.com/pouchdb/pouchdb/issues/4080))

This was a little-used functionality whose semantics are due to change in CouchDB 2.0.

* Removed `onChange` and `complete` callbacks - ([#4098](https://github.com/pouchdb/pouchdb/issues/4098))

These callbacks have long been replaced with the `EventEmitter`-style `changes()`, `replicate()` and `sync()` APIs, and are finally being removed. If you still have:

```js
db.changes({
  onChange: changeFun,
  complete: completeFun
});
```

You can replace them with:

```js
db.changes()
  .on('change', changeFun)
  .on('complete', completeFun);
```

* Removed `uptodate` event - ([#4100](https://github.com/pouchdb/pouchdb/issues/4100))

`uptodate` was an event introduced to indicate when a `live` replication had finished processing all current changes and was waiting on future changes. It has since been replaced by the `paused` event, which will do the same and additionally indicate whether the replication was paused due to an error. If you have:

```js
replication.on('uptodate', doneFun);
```

You can replace it with:

```js
replication.on('paused', doneFun);
```


PouchDB 3.0.0
======

* The browser build `pouchdb-nightly.js` has been renamed to `pouchdb.js`. It was never really a nightly anyway. ([#2146](https://github.com/pouchdb/pouchdb/issues/2146))
* `opts.server` has been deprecated from the `replicate()` and `sync()` APIs. You can still replicate from one HTTP server to another, but the data will flow through PouchDB rather than being server-initiated. ([#2313](https://github.com/pouchdb/pouchdb/issues/2313))
* You can no longer rely on errors to have an identifying name. Instead, rely on CouchDB-centric errors to have a status (i.e. `err.status` instead of `err.name`).  There are some that still have an identifying name, but **these could be removed at any time**. The upside of this is that stack traces should be more consistently helpful. ([#2545](https://github.com/pouchdb/pouchdb/issues/2545))

[Release blog post](http://pouchdb.com/2014/08/12/pouchdb-3.0.0.html)

PouchDB 2.0.0
=====

 * Removed `PouchDB.allDbs()` (available as [a plugin](https://github.com/nolanlawson/pouchdb-all-dbs) instead) [#1352](https://github.com/pouchdb/pouchdb/issues/1352)
 * Prototype-based db objects. This means that `var get = db.get` will blow up, so write `var get = db.get.bind(db)` instead. [#1150](https://github.com/pouchdb/pouchdb/issues/1150)
 * Prototype-based plugins API. Ditto for plugins. [#1387](https://github.com/pouchdb/pouchdb/issues/1387)

[Release blog post](http://calvinmetcalf.com/post/78223352156/pouchdb-2-0-0)
