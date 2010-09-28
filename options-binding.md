### Purpose
The `options` binding controls what options should appear in a drop-down list (i.e., a `<select>` element) or multi-select list (e.g., `<select size='6'>`). This binding cannot be used with anything other than `<select>` elements.

The value you assign should be an array (or observable array). The `<select>` element will then display one item for each item in your array.

Note: For a multi-select list, to set which of the options are selected, or to read which of the options are selected, use [[the `selectedOptions` binding|selectedOptions-binding]]. For a single-select list, you can also read and write the selected option using [[the `value` binding|value-binding]].

### Example 1: Drop-down list
    <p>Destination country: <select data-bind="options: availableCountries"></select></p>
    
    <script type="text/javascript">
	    var viewModel = {
			availableCountries : ko.observableArray(['France', 'Germany', 'Spain']) // These are the initial options
	    };
	    
	    // ... then later ...
	    viewModel.availableCountries.push('China'); // Adds another option
    </script>

### Example 2: Multi-select list
    <p>Choose some countries you'd like to visit: <select data-bind="options: availableCountries" size="5" multiple="true"></select></p>
    
    <script type="text/javascript">
	    var viewModel = {
			availableCountries : ko.observableArray(['France', 'Germany', 'Spain'])
	    };
    </script>

### Example 3: Drop-down list representing arbitrary JavaScript objects, not just strings
    <p>
    	Your country: 
    	<select data-bind="options: availableCountries, optionsText: 'countryName', value: selectedCountry, optionsCaption: 'Choose...'"></select>
    </p>
    
    <div data-bind="visible: selectedCountry"> <!-- Appears when you select something -->
        You have chosen a country with population 
        <span data-bind="text: selectedCountry() ? selectedCountry().countryPopulation : 'unknown'"></span>.
    </div>
    
    <script type="text/javascript">
    	// Constructor for an object with two properties
        var country = function(name, population) {
            this.countryName = name;
            this.countryPopulation = population;	
        };        
    
	    var viewModel = {
			availableCountries : ko.observableArray([
				new country("UK", 65000000),
				new country("USA", 320000000),
				new country("Sweden", 29000000)
			]),
			selectedCountry : ko.observable() // Nothing selected by default
	    };
    </script>

    
### Parameters

 * Main parameter
   **The remainder of this page is still being written**
         
 * Additional parameters 

   * `optionsCaption`
   * `optionsText`
   * `optionsValue`
   	 
### Dependencies

None, other than the core Knockout library.