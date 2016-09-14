olojs is a javascript library that allows concurrent manipulation of data structures. It works in NodeJS and in the Browser.

The supported data structures are javascript Object-like and Array-like objects.

olojs uses ES6 and it has been tested on Node 6.3.1 and Chrome 52

The olojs library includes the following modules:

* [olojs.deep][deep]
* [olojs.observable][observable]
* [olojs.remote][remote]

### Testing

In NodeJs:
```bash
path/to/olojs$ mocha test/index.js
```

In the browser:   
```
1) start an http server with root in the olojs folder, e.g.:  
  
        pah/to/olojs$ python -m http.server 8010

2) load the test script in the bowser:  

        localhost:8010/test/browser/index.html
```

For an interactive test:
```
1)  start a crossbar router:                

        path-to-olojs/test$ crossbar start

2)  start an object server in a new shell:  

        path-to-olojs/test/remote$ node server.js

3)  start an object client in a new shell:     
        
        path-to-olojs/test/remote$ node client.js

        You can start as many clients as you want. Each of therm will start a NodeJs REPL where you can interact with the shared object `o` and see the changes propagating to the publisher and from/to other clients.

4)  start an object client in the browser:

        localhost:8010/test/remote/client.html

        You can interact with the shared object `o` in the browser console.
```

[deep]: ./olojs.deep
[observable]: ./olojs.observable
[remote]: ./olojs.remote
