This module provides a class allowing to publish or subscribe objects.
  
# class Hub
This class represents a WAMP Router where clients can publish [ObservableObject][] instances
or subscribe to other's [ObservableObject][] instances.
The published instance and all the subscribed instances will be synchronized in real time.
Being each instance an [ObservableObject][], you can just use it a a normal object: 
*   all the changes you made will be automatically shared with the other instances;
*   if you [subscribe][Subscription] to [change][Change] notifications, all the changes (made either by you or remotely) will be notified to your callback
  
The Hub constructor accepts a websocket url and a WAMP realm as parameters.
Example:
```js
var hub = new Hub("ws:\\localhost:8010\ws", "test_realm");
```
  
### Hub.prototype.connect()
In order to establish a connection with the WAMP router, you must call the `connect()` method.
It returns a promise that resolves the hub itself once the connection is open.

Example using promises:
```js
var hub = new Hub("ws:\\localhost:8010\ws", "test_realm");
hub.connect()
.then(function (hub) {...})
.catch(function (err) {...});
```
Example using coroutines:
```js
co(function * () {
    var hub = yield (new Hub("ws:\\localhost:8010\ws", "test_realm")).connect();
    // ...
});
```
  
### Hub.prototype.publish(path, observableObject)
This method publishes your [ObservableObject][] on the hub, meaning that remote users
can `subscribe` to it and get a realtime synchronized copy.
The method accepts two parameters:
* path: a [Path][] object that represents the vrtual path where the observable object is mounted
* observableObject: the [ObservableObject][] to be shared  
  
It returns a promise that resolves when the publication is complete.
  
Example (using coroutines):
```js
co(function * () {
    var hub = yield (Hub("ws:\\localhost:8010\ws", "test_realm")).connect();
    var vector = new Observable({x:10, y:20, z:30});
    yield hub.publish('path.to.vector', vector);
    // ...
    // just use the vector object here
    // all the changes will be applied to the subscriber copies
    // ...
});
```
  
### Hub.prototype.subscribe(path)
This method subscribes to an [ObservableObject][] published on the hub by a remote user.
  
The method requires the path of the object as parameter and returns a promise that
resolves a real-time syncronized copy of the original observable object.
  
Example (using coroutines):
```js
co(function * () {
    var hub = yield (Hub("ws:\\localhost:8010\ws", "test_realm")).connect();
    var vector = yield hub.subscribe('path.to.vector');
    // ...
    // just use the vector observable object here
    // all the changes will be synchronized with the master copy
    // which in turn will propagate the changes to all the other subscribers
    // ...
});
```
  
### Hub.prototype.diconnect()
Closes the connection.
  
[olojs.deep]: ./olojs.deep  
[Path]: ./olojs.deep#class-path  
[Change]: ./olojs.deep#class-change  
[equal]: ./olojs.deep#function-equalobj1-obj2  
[copy]: ./olojs.deep#function-copyobj  
[diff]: ./olojs.deep#function-diffoldobj-newobj  
[assign]: ./olojs.deep#function-assigndest-orig  
  
[olojs.observable]: ./olojs.observable
[ObservableObject]: ./olojs.observable#class-observableobject  
[ObservableArray]: ./olojs.observable#class-observablearray  
[Observable]: ./olojs.observable#function-observableobj  
[Subscription]: ./olojs.observable#class-subscription  
[Hub]: #class-hub
  
