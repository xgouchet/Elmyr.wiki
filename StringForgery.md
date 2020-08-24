
`@Target([AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.FIELD, AnnotationTarget.PROPERTY]) annotation class StringForgery`

Mark a field, property or method parameter as a String forgery.

### Parameters

`value` - the [StringForgeryType](StringForgeryType) of String to forge ([StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL) by default)

`case` - the case to use ([Case.ANY](Case#ANY) by default).
This will only be used for the following types :
[StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL), [StringForgeryType.ALPHA_NUMERICAL](StringForgeryType#ALPHA_NUMERICAL), [StringForgeryType.NUMERICAL](StringForgeryType#NUMERICAL),
[StringForgeryType.HEXADECIMAL](StringForgeryType#HEXADECIMAL)

## Constructors

### &lt;init&gt;

`StringForgery(value: `[`StringForgeryType`](StringForgeryType)` = StringForgeryType.ALPHABETICAL, case: `[`Case`](Case)` = Case.ANY)`

Mark a field, property or method parameter as a String forgery.

##### Parameters

`value` - the [StringForgeryType](StringForgeryType) of String to forge ([StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL) by default)

`case` - the case to use ([Case.ANY](Case#ANY) by default).
This will only be used for the following types :
[StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL), [StringForgeryType.ALPHA_NUMERICAL](StringForgeryType#ALPHA_NUMERICAL), [StringForgeryType.NUMERICAL](StringForgeryType#NUMERICAL),
[StringForgeryType.HEXADECIMAL](StringForgeryType#HEXADECIMAL)
## Properties

### case

`val case: `[`Case`](Case)

the case to use ([Case.ANY](Case#ANY) by default).
This will only be used for the following types :
[StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL), [StringForgeryType.ALPHA_NUMERICAL](StringForgeryType#ALPHA_NUMERICAL), [StringForgeryType.NUMERICAL](StringForgeryType#NUMERICAL),
[StringForgeryType.HEXADECIMAL](StringForgeryType#HEXADECIMAL)


### value

`val value: `[`StringForgeryType`](StringForgeryType)

the [StringForgeryType](StringForgeryType) of String to forge ([StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL) by default)

