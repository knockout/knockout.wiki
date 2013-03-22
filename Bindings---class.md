This binding allows you set an arbitrary css class for an element. It requires jQuery.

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

Here's an alternate version that uses Knockout only (no jQuery):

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

Example:

    <table>
        <tbody data-bind="foreach: datasets">
            <tr data-bind="class: rowClass">
                <td data-bind="text: title"></td>
                <td data-bind="text: dataCount"></td>
            </tr>
        </tbody>
    </table>

Here's a [demonstration fiddle](http://jsfiddle.net/mbest/NBmjh/) and an [expanded fiddle](http://jsfiddle.net/Koviko/z7gj7/) comparing it to `attr` (thanks Koviko).

## Observable Array support

Here's an example of the binding which accepts either a single observable or an observable array:

```js
//
// Observable CSS Class Binding
//
ko.bindingHandlers.cssClass = {
    update: function (element, valueAccessor) {
        var cssClass = ko.utils.unwrapObservable(valueAccessor()),
            prevCssClass = element['__ko__previousClassValue__'];
        
        if (Object.prototype.toString.call(prevCssClass) === '[object Array]') {
            prevCssClass = prevCssClass.concat();
            
            ko.utils.arrayForEach(prevCssClass, function (classAccessor) {
                var value = ko.utils.unwrapObservable(classAccessor);
                ko.utils.toggleDomNodeCssClass(element, value, false);
            });
        } else if (prevCssClass) {
            ko.utils.toggleDomNodeCssClass(element, prevCssClass, false);
        }
        
        if (Object.prototype.toString.call(cssClass) === '[object Array]') {
            cssClass = cssClass.concat();
            
            ko.utils.arrayForEach(cssClass, function (classAccessor) {
                var value = ko.utils.unwrapObservable(classAccessor);
                ko.utils.toggleDomNodeCssClass(element, value, true);
            });
        } else if (cssClass) {
            ko.utils.toggleDomNodeCssClass(element, cssClass, true);
        }
        
        element['__ko__previousClassValue__'] = cssClass;
    }
};
```

Here's an [example Fiddle illustrating its use](http://jsfiddle.net/kamranayub/3ahUA/).