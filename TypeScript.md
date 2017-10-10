## Typings
[@types/knockout](https://www.npmjs.com/package/@types/knockout)

```
npm install --save-dev @types/knockout
```

This package provides some type definitions in global namespace.

```js
let name: KnockoutObservable = ko.observable("John");
let upper: KnockoutComputed = ko.computed(() => name().toUpperCase());
```
## Decorators

There are two different libraries for decorators support:

* [variotry/knockout-decorator](https://github.com/variotry/knockout-decorator)
  
  ```
  npm install --save vt-knockout-decorator
  ```
* [gnaeus/knockout-decorators](https://github.com/gnaeus/knockout-decorators)
  
  ```
  npm install --save knockout-decorators
  ```

These plugins will allow you to be away with parentheses.

```js
@component("person-view", `
  <div>Name: <span data-bind="text: fullName"></span></div>
  <div>Age: <span data-bind="text: age"></span></div>
`)
class PersonView {
  @observable firstName = "John";
  @observable lastName = "Doe";
  @observable age = 18;
  
  @computed get fullName() {
    return this.firstName + " " + this.lastName;
  }
}
```