PouchDB will try to detect if it's in a Cordova/Phonegap instance. However, you must create and use PouchDB inside an `onDeviceReady()` function, especially if you are using the [SQLite Plugin](https://github.com/brodysoft/Cordova-SQLitePlugin/), because PouchDB can only detect the SQLite Plugin after the `deviceready` event.

Here's an example of PouchDB usage in Phonegap:

```js
var db;

function onDeviceReady() {
  db = new PouchDB("helloworld");
  // okay, now we have our database
}

// The below, or something like it, is necessary 
// to use PouchDB functionality!
document.addEventListener("deviceready", onDeviceReady, false);
```

If you get stuck, there is a tutorial with sample apps available at [pouchdb-phonegap-cordova](https://github.com/nolanlawson/pouchdb-phonegap-cordova). You may also want to check out [pouchdb-ionic](https://github.com/nolanlawson/pouchdb-ionic).