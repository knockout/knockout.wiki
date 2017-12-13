Information on jQuery promise: http://api.jquery.com/category/deferred-object/

```javascript
ko.when = function(observable) {
    var deferred = $.Deferred(), value = observable.peek(), subs;
    if (value) {
        deferred.resolve(value);
    } else {
        subs = observable.subscribe(function(newValue) {
            if (newValue) {
                subs.dispose();
                deferred.resolve(newValue);
            }
        });
    }
    return deferred;
};
```

***
Variant with condition parameter
* ko.when(observable) promise is resolved once `observable()` gets true
* ko.when(observable, condition) promise is resolved once `condition(observable())` gets true

```javascript
ko.when = function(observable, condition) {
    var deferred = $.Deferred(), value = observable.peek(), subs;
    if (condition ? condition(value) : value) {
        deferred.resolve(value);
    } else {
        subs = observable.subscribe(function(newValue) {
            if (condition ? condition(newValue) : newValue) {
                subs.dispose();
                deferred.resolve(newValue);
            }
        });
    }
    return deferred;
};
```

