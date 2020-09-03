
`@Target([AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.FIELD, AnnotationTarget.PROPERTY]) annotation class MapForgery`

Mark a field, property or method parameter as a map forgery.

### Parameters

`key` - a [AdvancedForgery](AdvancedForgery) describing how to forge the keys in the map. Leave default if your Map uses custom
objects with existing [ForgeryFactory](ForgeryFactory) as keys.

`value` - a [AdvancedForgery](AdvancedForgery) describing how to forge the values in the map.  Leave default if your Map uses custom
objects with existing [ForgeryFactory](ForgeryFactory) as values.

## Constructors

### &lt;init&gt;

`MapForgery(key: `[`AdvancedForgery`](AdvancedForgery)` = AdvancedForgery(), value: `[`AdvancedForgery`](AdvancedForgery)` = AdvancedForgery())`

Mark a field, property or method parameter as a map forgery.

##### Parameters

`key` - a [AdvancedForgery](AdvancedForgery) describing how to forge the keys in the map. Leave default if your Map uses custom
objects with existing [ForgeryFactory](ForgeryFactory) as keys.

`value` - a [AdvancedForgery](AdvancedForgery) describing how to forge the values in the map.  Leave default if your Map uses custom
objects with existing [ForgeryFactory](ForgeryFactory) as values.
## Properties

### key

`val key: `[`AdvancedForgery`](AdvancedForgery)

a [AdvancedForgery](AdvancedForgery) describing how to forge the keys in the map. Leave default if your Map uses custom
objects with existing [ForgeryFactory](ForgeryFactory) as keys.


### value

`val value: `[`AdvancedForgery`](AdvancedForgery)

a [AdvancedForgery](AdvancedForgery) describing how to forge the values in the map.  Leave default if your Map uses custom
objects with existing [ForgeryFactory](ForgeryFactory) as values.

