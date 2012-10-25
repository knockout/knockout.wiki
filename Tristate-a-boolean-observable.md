# dummy
# Use Case
You store some boolean attribute on a record. However, you require data entry to provide an affirmative selection into either of the true or false state, and must therefore default it to an unknown state.

This can be achieved in the UI by presenting a pair of radio buttons, which both must initially be unchecked.

# Code
```javascript
/*****************************************************************************
 *
 *  tri-state boolean radio wrapper
 *
 *  This allows you to tri-state a boolean observable for the case where
 *  the default value is unknown.
 *
 *  Usage:
 *
 *  function vm() {
 *    this.actualValue = ko.observable();
 *    this.triState    = tristateRadioObservable(this.actualValue);
 *  }
 *
 *  create two radio buttons:
 *
 *  <input type="radio" name="same" value="t" data-bind="checked: triState">Yes
 *  <input type="radio" name="same" value="f" data-bind="checked: triState">No
 *
 *  Now, they will both initially be unchecked so long as the underlying
 *  observable is neither exactly true nor false.
 *
 ****************************************************************************/
function tristateRadioObservable(observable) {
	return ko.computed({
		read: function() {
			var val = observable();
			if (val === true) {
				return "t";
			} else if (val === false) {
				return "f";
			} else {
				return "";
			}                
		},
		write: function(value) {
			observable(value == 't');
		}
	});
};
```
# Note
This is not necessary if there are two possible *textual* values which need to be tristated. This helps in the case where the values must be converted to actual javascript boolean types rather than mere strings, since you can't set a radio's value attribute to a javascript boolean type (that I'm aware of).
