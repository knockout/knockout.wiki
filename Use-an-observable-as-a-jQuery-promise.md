Information on jQuery promise: http://api.jquery.com/category/deferred-object/

```javascript
ko.when = function(observable) {
    var value = observable.peek();
    if (value)
        return value;
    var deferred = $.Deferred(),
        subs = observable.subscribe(function(newValue) {
            if (newValue) {
                subs.dispose();
                deferred.resolve(newValue);
            }
        });
    return deferred;
};
```