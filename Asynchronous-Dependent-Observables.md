Dependent observables have to return a value synchronously. But what if you want to use a dependent observable to represent some data that you fetch using an asynchronous Ajax request?

For example, you might have a set of observables to represent query parameters, e.g.,

    this.pageIndex = ko.observable(0);
    this.sortColumn = ko.observable("lastName");
    this.sortOrder = ko.observable("asc");

Conceptually, it makes sense to have a [dependent observable](http://knockoutjs.com/documentation/dependentObservables.html) to represent the result of performing a query using these parameters. After all, the result of the query is a function of the query parameters. 

## Manually capturing the asynchronous result

The traditional way to capture an asynchronous result is to set up a further observable - let's call it `queryResults` - and then use a dependent observable to detect changes on any of the query parameters and populate `queryResults` asynchronously as a side-effect. For example,

    this.queryResults = ko.observable();
    ko.dependentObservable(function() {
        // Whenever "pageIndex", "sortColumn", or "sortDirection" change, this function will re-run and issue
        // an Ajax request. When the Ajax request completes, assign the resulting value to "queryResults"
        $.ajax("someUrl", {
            data: { pageNum: this.pageIndex, sortBy: this.sortColumn, sortDirection: this.sortOrder },
            success: this.queryResults
        });
    }, this);

The reason why the `$.ajax` call is wrapped inside a `ko.dependentObservable` is to ensure the request will be issued not just once when this code first runs, but also re-issued each time any query parameter changes. Automatic dependency tracking will detect the dependencies on `pageIndex`, `sortColumn`, and `sortDirection` and force re-evaluation when they change.

