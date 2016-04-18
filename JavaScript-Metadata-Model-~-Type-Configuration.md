## Issues
* Configuration attributes that are not known in a type should be _ignored_.
  * Develop a `Base#extend` keyword argument for supporting this?
* All configurations are loaded at once...
* How to order configurations by AMD module id lexicographical order?
* Ignoring locale internal hierarchy?
* Recursive merging of specs — standard rules for
  * `undefined`, `null` ?
  * arrays replace
  * direct Objects merge
* Themes are not seen as one with configuration
* Still no way to attach events to models (no event metadata and no "on" method that accepts some configuration syntax).
* Integration with Nick's configuration infrastructure.
* The DI / IoC story isn't the best right now.

## Notes

* Ideally, we would insert-sort rules on `addConfig`?
* "container" variable : document that it should be namespaced somehow, using an owned name (e.g. "pentaho.analyzer", "pentaho.cdf")
  * Reserve "pentaho*" _prefixed_ ids for Pentaho.


## Classes Sketch

```js
pentaho.type.spec.ITypeConfiguration =
{
    ordinal:  123, // implied from either AMD load order or explicit `addConfig` calls. 
    rules: [ !pentaho.type.spec.ITypeConfigurationRule ]
}

pentaho.type.spec.ITypeConfigurationRule = 
{
    ordinal:  2, // implied from order in its ITypeConfiguration#rules array
    priority: 0, // Defaults to 0. ]-Infinity, +Infinity[
    select: { 
        // arbitrary selection variables, with type:
        // *  nully | missing -> any value
        // * array of (non-array, non-nully) values
        // * one non-value
        user: "crusso",
        container: "analyzer",
        
        // Defaults to the root type "pentaho.type.Instance"
        type: ["pentaho/visual/ccc/bar", "pentaho/visual/ccc/heatGrid"]
    },
    apply: { // @type pentaho.type.spec.ITypeProto
      isBrowsable: false,
      props: {
       xAxis: {
         isRequired: true
       }
      }
    }
}

pentaho.type.IConfigurationService = {

   addConfig: function(config: !pentaho.type.ITypeConfiguration) 
   {
   }
   
   selectConfig: function(context: !pentaho.type.Context, typeId: string) : pentaho.type.spec.ITypeProto 
   {
   }
}

// Singleton class that implements pentaho.type.IConfigurationService.
// @amd {pentaho.type.ConfigurationService} pentaho/type/configurationService
// Loads **all** type configurations from `pentaho/service!pentaho.type.ITypeConfiguration`.
pentaho.type.ConfigurationService = {
  
}
```

`pentaho/visual/ccc/config/config.js` file
```js
define(function() {
  return {
    rules: [
      {
        select: {},
        apply: {}
      }
    ]
  };
});
```

`amd-config.js` file
```js

require.config({
   config: {
     "pentaho/service": {
        "pentaho/visual/ccc/config" : "pentaho.type.ITypeConfiguration"
        
        // The configuration service implementation!
        "pentaho/type/configurationService" : "pentaho.type.IConfigurationService"
     }
   }
});
```