
`@Target([AnnotationTarget.VALUE_PARAMETER, AnnotationTarget.FIELD, AnnotationTarget.PROPERTY]) annotation class StringForgery`

Mark a field, property or method parameter as a String forgery.

### Parameters

`type` - the [StringForgeryType](StringForgeryType) of String to forge ([StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL) by default)

`case` - the case to use ([Case.ANY](Case#ANY) by default, doesn't apply to regex). This will only be used for the
following types :
[StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL), [StringForgeryType.ALPHA_NUMERICAL](StringForgeryType#ALPHA_NUMERICAL), [StringForgeryType.NUMERICAL](StringForgeryType#NUMERICAL),
[StringForgeryType.HEXADECIMAL](StringForgeryType#HEXADECIMAL)

`size` - the size of the String, or -1 for a random size (doesn't apply to regex).

`regex` - the regex pattern to match (leave empty to use the type, case and size instead).

## Constructors

### &lt;init&gt;

`StringForgery(type: `[`StringForgeryType`](StringForgeryType)` = StringForgeryType.ALPHABETICAL, case: `[`Case`](Case)` = Case.ANY, size: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = -1, regex: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)` = "")`

Mark a field, property or method parameter as a String forgery.

##### Parameters

`type` - the [StringForgeryType](StringForgeryType) of String to forge ([StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL) by default)

`case` - the case to use ([Case.ANY](Case#ANY) by default, doesn't apply to regex). This will only be used for the
following types :
[StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL), [StringForgeryType.ALPHA_NUMERICAL](StringForgeryType#ALPHA_NUMERICAL), [StringForgeryType.NUMERICAL](StringForgeryType#NUMERICAL),
[StringForgeryType.HEXADECIMAL](StringForgeryType#HEXADECIMAL)

`size` - the size of the String, or -1 for a random size (doesn't apply to regex).

`regex` - the regex pattern to match (leave empty to use the type, case and size instead).
## Properties

### case

`val case: `[`Case`](Case)

the case to use ([Case.ANY](Case#ANY) by default, doesn't apply to regex). This will only be used for the
following types :
[StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL), [StringForgeryType.ALPHA_NUMERICAL](StringForgeryType#ALPHA_NUMERICAL), [StringForgeryType.NUMERICAL](StringForgeryType#NUMERICAL),
[StringForgeryType.HEXADECIMAL](StringForgeryType#HEXADECIMAL)


### regex

`val regex: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)

the regex pattern to match (leave empty to use the type, case and size instead).


### size

`val size: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)

the size of the String, or -1 for a random size (doesn't apply to regex).


### type

`val type: `[`StringForgeryType`](StringForgeryType)

the [StringForgeryType](StringForgeryType) of String to forge ([StringForgeryType.ALPHABETICAL](StringForgeryType#ALPHABETICAL) by default)

