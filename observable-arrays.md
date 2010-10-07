If you want to detect and respond to changes on one object, you'd use an [[observable|observables]]. If you want to detect and respond to changes of a *collection of things*, use an `observableArray`. This is useful in many scenarios where you're displaying or editing multiple values and need repeated sections of UI to appear and disappear as items are added and removed.

### Example

    var myObservableArray = ko.observableArray([]);  // Initially an empty array
    myObservableArray.push('Some value');            // Adds the value and notifies observers

To see how you can bind the `observableArray` to a UI and let the user modify it, see [[the simple list example|http://knockoutjs.com/examples/simpleList.html]].

# Key point: An `observableArray` tracks which objects are *in* the array, *not* the state of those objects

Simply putting an object into an `observableArray` doesn't make all of that object's properties themselves observable. Of course, you can make those properties observable if you wish, but that's an independent choice. An `observableArray` just tracks which objects it holds, and notifies listeners when objects are added or removed.

### Reading information from an `observableArray`

Behind the scenes, an `observableArray` is actually an [[observable|observables]] whose value is an array (plus, `observableArray` adds some additional features I'll describe in a moment). So, you can get the underlying JavaScript array by invoking the `observableArray` as a function with no parameters, just like any other observable. Then you can read information from that underlying array. For example,

    alert('The length of the array is ' + myObservableArray().length);
    alert('The first element is ' + myObservableArray()[0]);

Technically you can use any of the native JavaScript array functions to operate on that underlying array, but normally there's a better alternative. KO's `observableArray` has equivalent functions of its own, and they're more useful because:

 1. They work on all targeted browsers. (For example, the native JavaScript `indexOf` function doesn't work on IE 8 or earlier, but KO's `indexOf` works everywhere.)
 1. For functions that modify the contents of the array, such as `push` and `splice`, KO's methods automatically trigger the dependency tracking mechanism so that all registered listeners are notified of the change, and your UI is automatically updated.
 1. The syntax is more convenient. To call KO's `push` method, just write `myObservableArray.push(...)`. This is slightly nicer than calling the underlying array's `push` method by writing `myObservableArray().push(...)`.
 
The rest of this page describes `observableArray`'s functions for reading and writing array information.

## indexOf

The `indexOf` function returns the index of the first array item that equals your parameter. For example, `myObservableArray.indexOf('Blah')` will return the zero-based index of the first array entry that equals `Blah`, or the value `-1` if no matching value was found.

## slice

The `slice` function is the `observableArray` equivalent of the native JavaScript `slice` function (i.e., it returns the entries of your array from a given start index up to a given end index). Calling `myObservableArray.slice(...)` is equivalent to calling the same method on the underlying array (i.e., `myObservableArray().slice(...)`).

### Manipulating an `observableArray`

*The rest of this page is still being written*

## pop, push, reverse, shift, sort, splice, unshift

## remove and removeAll

## destroy and destroyAll

