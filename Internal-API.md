## Documentation of the internal functions available inside pouch
### ajax
ajax is the method to make http requests, it is also available as a method 'request' on the http adapter db object. it takes two parameters options and callback, and it returns an object that has the method abort() which can be used to cancel an in progress request. The options it takes are:
* method: what type of http request, "GET","POST","HEAD", etc. Defaults to "GET". Note: previously this was 'type'.
* json: true if json, false otherwise, defaults to true.
* headers: object with key value pairs for use as headers.
* timeout:how long to wait before canceling the request, defaults to 10000 (10 seconds), set to 0 to disable. 
* auth: object of the form {username : "YourUsername",password:"your password"}, use if you want to set auth header.
* body: for a post or put request this is the body, if json is true, parsed as json. 

### extend
extend is identical to [jQuery's version](http://api.jquery.com/jQuery.extend/) except you call it with extend() instead of $.extend()