PouchDB has an extensive test suite that is run on every pull request and checkin to ensure we dont break things going forward. We currently use QUnit to run the tests in both Web Browsers and node.js

The first thing you will want to do is ensure you can get the current tests passing. The test suite should be fully passing at all times so if you see a failure (after several runs) then investigate it before proceeding.

The browser test suite requires a running CouchDB instance in 'Admin Party' mode, you can either download CouchDB from http://couchdb.apache.org/ or you can signup to http://iriscouch.com. 

PouchDB has various dependancies on node.js, you will need node.js installed and then make sure to install the PouchDB dependancies, you can then start a development server.

    $ cd pouchdb
    $ npm install -g grunt-cli
    $ npm install
    $ grunt connect cors-server forever

or if you arent running CouchDB on 127.0.0.1:5984 then:

    $ grunt connect cors-server:2020:http://myhost.iriscouch.com forever

You should then be able to visit http://127.0.0.1:8000/tests/test.html in your browser of choice to see the test suite run. 

Note that if you just want to run tests in specific files, you can do something like this:
http://127.0.0.1:8000/tests/test.html?testFiles=test.basics.js,test.views.js

If you want to run the node.js PouchDB test suite you can run: 

    $ grunt node-qunit

Tests should always pass, if you see a failure then run the test suite again to ensure it wasnt an intermittent failure. If you reliably see any failed tests then you will need to investigate before doing further work.

From then its simple, try looking for a test similar to the test you want to write in tests/test.*.js, copy it and amend it to exactly what you want to test. Refresh the browser to run your tests and check thier status.

Remember that tests should include plenty of asserts `ok(!err, "Wrote initial Document")` and the tests should be standalone and be able to be run and pass by itself.

Cheers for being an awesome tester :)