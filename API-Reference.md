# Bindings
## attr
### Purpose
Set the value of any attribute for the DOM node.
### Parameter
A JavaScript object in which the property names correspond to attribute names, and the values correspond to the attribute values. If an observable is referenced the value will be updated accordingly.
### Example
`<a data-bind="attr: {'href': url, 'title': linkTitle}">link text</a>`

## checked
### Purpose
Tie the state of a checkbox or radio button form control to a view model.
### Methods
* checkbox state tied to a boolean observable
When tied to an observable, the javascript thruthiness determines the checked state of the checkbox. When checked it will set the observable to true, when unchecked to false.
* checkbox state tied to a observable array

When tied to an observableArray, the checkbox's value attribute is used to determine the checked state of the checkbox. If the value is found in the array, it will be checked. If the user checks the box, the value will be added to the array. If unchecked, the value will be removed from the array.
* radio state tied to an observable value
Tied to an observable value, if the radio's value attribute matches the observable's value, it will be checked.

## click
## css
## disable
## enable
## event
## foreach
## hasfocus
## html
## if
## ifnot
## options
## repeat
## selectedOptions
## style
## submit
## template
## text
## uniqueName
## value
## visible
## with

# Overview
View Models
observables
Binding Contexts
Pub/Sub Model
Templates
What you can do
- custom binding handlers
- extend observables
- custom pub/sub
- custom functions with fn
- event handling
- plugins

# Common Plugins and Integrations
mapping
throttle
AMD
RequireJS
sammy

# Resources
main project website
project github
- issue tracker
- wiki
- Ryan's blog

# Contributed solutions gathered from around the web

- google group