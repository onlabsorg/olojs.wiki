This module provides classes and function for deep manipulation of
objects and arrays.


# class Path
A Path object represents a sequence of object keys (same concept of direcory path).
It is implemented as an array of names and numbers.  
  
    ['path',3,'to','target']
  
The Path constructor accepts a variable number of arguments. Each of them can be:  
* a path represented as a string (e.g. `"a[3].b.c"`)
* a path represented as an array (e.g. `['a',3,'b','c']`)
* another Path object  
  
Example:  

```js
new Path('a', 'b', 'c')                 // -> ['a','b','c']
new Path('a.b', 'c.d.e')                // -> ['a','b','c','d','e']
new Path('a', 'b.c.d', ['e','f','g'])   // -> ['a','b','c','d','e','f','g']
new Path('a', 'b.c', ['d[8].e.f','g'])  // -> ['a','b','c','d',8,'e','f','g']
```

### Path.prototype.slice(begin, end)
It works as [Array.prototype.slice](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/slice), with the only difference that the
return value is a [Path][] object.

### Path.prototype.lookup(obj)
Takes an object or arry as parameter and returns the value of the
object property at the deep path or undefined if no match can be found.

Example:  

```js
var obj = {a:[10,{b:2}]}
query(obj, "a[1].b")        // -> obj.a[1].b -> 2
query(obj, ['a',1,'b'])     // -> obj.a[1].b -> 2
query(obj, ['a[1]','b'])    // -> obj.a[1].b -> 2
query(obj, "a.x")           // -> undefined
query(obj, "a.1.b")         // -> undefined, because obj.a is an Array
```

### Path.prototype.toString()

Retruns the string represtnatation of the path.

```js
String(Path('a','b','c'))       // -> "a.b.c"
String(Path('a','b',1,'c'))     // -> "a.b[1].c"
```

# function equal(obj1, obj2)
Compares the two objects and returns true if they are deeply equal.
If obj1 has the symbol `deep.$equal`, `equal(obj1, obj2)` will return 
`obj1[deep.$equal](obj2)`.  
  
Example:  

```js
equal({a:1,b:[1,2,3]}, {a:1,b:[1,2,3]})     // -> true
equal({a:1,b:[1,2,3]}, {a:1,b:[1,2,4]})     // -> false
equal([1,2,3], [1,2,3])                     // -> true
equal([1,2,3], [1,2,{}])                    // -> false

// It works also with primitive values, although you don't wanna use it this way
equal(1, 1)             // -> true
equal(1, 2)             // -> false
equal("abc", "abc")     // -> true
equal("abc", "def")     // -> false
``` 

# function copy(obj)
Creates and returns a deep copy of the given object.  
  
If `obj` has the symbol `deep.$copy`, `copy()` will return `obj[deep.$copy]()`.  

Example:

```js
var obj1 = {a:1, b:2, c:[3,4,5]};
var obj2 = copy(obj1);
equal(obj1, obj2)           // -> true
obj1 === obj2               // -> false
```

# class Change 
  
    var change = new Change(path, oldValue, newValue)  
  
This object represents an athomic change in an object or an array. 
  
A change is defined by three properties: 
* `path`: the [Path][] of the property/item that changes
* `old` : the value of the property/item before change
* `new` : the value of the property/item after change
  
If both `old` and `new` are defined, the change represents a `set` operation.  
If only `old` is defined, the change represents a `delete` operation.  
If only `new` is defined, the change represents an `insert` operation.  
  
### Properties
* `change.path` : the [Path][] that changes.
* `change.old`  : the value befor change. If this is undefined, the change is an `insert` operation.
* `change.old`  : the value after change. If this is undefined, the change is a `delete` operation.

### Change.prototype.apply(obj)
Changes the obj according to this change specification and returns the applied
change or null in case of failure.  
  
In order to succeed, the following conditions must be matched:
* the obj value before change must be deeply equal to the change.old property
* the Path change.path must exist in obj
    
Example:
```js
var obj = {a:1, b:2, c:[3,4,5]};
(new Change(['a'],1,10)).apply(obj)         // results in obj.a = 10
(new Change(['d'],undefined,6)).apply(obj)  // results in obj.d = 6
(new Change(['a'],1)).apply(obj)            // results in deletes obj.a
(new Change(['a'],2,10)).apply(obj)         // fails because obj.a !== 2
(new Change(['c',0],3,30)).apply(obj)           // results in obj.c[0] = 30
(new Change(['c',1],4)).apply(obj)              // results in obj.c.splice(1,1)
(new Change(['c',1],undefined,4)).apply(obj)    // results in obj.c.splice(1,0,4)
(new Change(['c','1'],4,40)).apply(obj)         // fails because '1' means object key, not array index
```

### Change.prototype.SubChange(path)
Generates a new equivalent change object that applies to a subpath.  
For example: `change` applied to `obj` produces the same resuts as `change.SubChange("a.b")`
applied to `obj.a.b`.  
  
Example:
```js
var obj = {a: {b: { c: 1 }}};
var change = new Change('a.b.c', 1, 10);
var subChange = change.SubChange('a.b');    // -> new Change('c', 1, 10)
```

# function diff(oldObj, newObj)
Compares oldObj and newObj and returns the array of [Change][] objects that need to be
applied to oldObj to make it deeply equal to newObj.  
  
If oldObj has the symbol `deep.$diff`, `diff()` will return `oldObj[deep.$diff](newObj)`.

# function assign(dest, orig)
Applies to `dest` the minimum number of changes required to make it deeply equal `orig`.  
After running this function successfully: `equal(dest,orig)` will return true.  
  
Returns the array of the applied [Change][] objects.

[Path]: #class-path  
[Change]: #class-change  
[equal]: #function-equalobj1-obj2  
[copy]: #function-copyobj  
[diff]: #function-diffoldobj-newobj  
[assign]: #function-assigndest-orig  
  
[olojs.observable]: ./docs/observable.md  
[ObservableObject]: ./docs/observable.md#class-observableobject  
[ObservableArray]: ./docs/observable.md#class-observablearray  
[Observable]: ./docs/observable.md#function-observableobj  
[Subscription]: ./docs/observable.md#class-subscription  
  
[olojs.remote]: ./docs/remote.md  
[Hub]: ./docs/remote.md#class-hub  

