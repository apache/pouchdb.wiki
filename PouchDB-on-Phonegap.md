PouchDB will try to detect if it's in a Cordova/Phonegap instance. However, there are a few things that you, the developer, must think about.

1. Note that you must create and use PouchDB inside an `onDeviceReady()` function, because we use websql on Phonegap, which only becomes available to us after the `deviceready` event.
2. In order to test PouchDB on Phonegap, you have to stick the tests/ folder inside of a cordova app and wrap all of webrunner.js in a function that is triggered on a `deviceready` event, because webrunner.js is usually used for browser. Contact @howonlee if you can't get it working.
3. Note that allDocs and query methods will return 0 results unless you uninstall your app every time you want to test changes ([tested on Android](https://github.com/daleharvey/pouchdb/issues/820)). 

Here's an example of PouchDB usage in Phonegap:

```
var database;

// The below, or something like it, is necessary to use PouchDB functionality!
document.addEventListener("deviceready", onDeviceReady, false);

function onDeviceReady(){
    new PouchDB("helloworld", {}, function (err, db) {
        if (err) {
            console.log("Error while creating database: " + err)
            for(var e in err) {
                console.log("Error element: " + e + " -> "  + err[e]);
            }
            return;
        }
        console.log("Successfully made new database");
        database = db;
        db.post({title: "Hello, World!" }, {}, function (err, response) {
            console.log("Created doc: " + response.ok);
            console.log("Doc ID:  " + response.id)
            console.log("Revision: " + response.rev)
        })
    });
};
```