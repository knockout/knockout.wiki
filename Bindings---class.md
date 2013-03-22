This binding allows you set an arbitrary css class for an element. It requires jQuery.

```js
    ko.bindingHandlers['class'] = {
        'update': function(element, valueAccessor) {
            if (element['__ko__previousClassValue__']) {
                $(element).removeClass(element['__ko__previousClassValue__']);
            }
            var value = ko.utils.unwrapObservable(valueAccessor());
            $(element).addClass(value);
            element['__ko__previousClassValue__'] = value;
        }
    };
```

Here's an alternate version that uses Knockout only (no jQuery):

```js
    ko.bindingHandlers['class'] = {
        'update': function(element, valueAccessor) {
            if (element['__ko__previousClassValue__']) {
                ko.utils.toggleDomNodeCssClass(element, element['__ko__previousClassValue__'], false);
            }
            var value = ko.utils.unwrapObservable(valueAccessor());
            ko.utils.toggleDomNodeCssClass(element, value, true);
            element['__ko__previousClassValue__'] = value;
        }
    };
```

Example:

```html
    <table>
        <tbody data-bind="foreach: datasets">
            <tr data-bind="class: rowClass">
                <td data-bind="text: title"></td>
                <td data-bind="text: dataCount"></td>
            </tr>
        </tbody>
    </table>
```

Here's a [demonstration fiddle](http://jsfiddle.net/mbest/NBmjh/) and an [expanded fiddle](http://jsfiddle.net/Koviko/z7gj7/) comparing it to `attr` (thanks Koviko).

## Observable Array support

Here's an example of the binding which accepts either a single observable or an observable array:

```js
//
// Observable CSS Class Binding
//
ko.bindingHandlers['class'] = {
    update: function (element, valueAccessor) {
        var currentValue = ko.utils.unwrapObservable(valueAccessor()),
            prevValue = element['__ko__previousClassValue__'];
        
        // Remove old value(s) (preserves any existing CSS classes)
        if (Object.prototype.toString.call(prevValue) === '[object Array]') {
          
            // Store a copy of the array
            prevValue = prevValue.concat();
            
            ko.utils.arrayForEach(prevValue, function (cssClass) {
              var value = ko.utils.unwrapObservable(cssClass);
              ko.utils.toggleDomNodeCssClass(element, value, false);
            });
        } else if (prevValue) {
            ko.utils.toggleDomNodeCssClass(element, prevValue, false);
        }
        
        // Set new value(s)
        if (Object.prototype.toString.call(currentValue) === '[object Array]') {
          
            // Store a copy of the array
            currentValue = currentValue.concat();
            
            ko.utils.arrayForEach(currentValue, function (cssClass) {
              var value = ko.utils.unwrapObservable(cssClass);
              ko.utils.toggleDomNodeCssClass(element, value, true);
            });
        } else if (currentValue) {
            ko.utils.toggleDomNodeCssClass(element, currentValue, true);
        }
        
        // Set previous value
        element['__ko__previousClassValue__'] = currentValue;
    }
};
```

Here's an [example Fiddle illustrating its use](http://jsfiddle.net/kamranayub/3ahUA/).